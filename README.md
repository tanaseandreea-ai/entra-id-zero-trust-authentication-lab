# Zero Trust Authentication Modernization in Microsoft Entra ID

## 1. Executive Summary & Business Context
**VeloTech** (a mid-sized European financial technology organization) relied on legacy password-based authentication and vulnerable SMS/voice MFA methods. This created critical exposure to Adversary-in-the-Middle (AiTM) phishing attacks against privileged administrators, slow login experiences for finance staff, and high IT Help Desk ticket volume for password resets.

This project implements a layered **Zero Trust Identity & Access Management (IAM)** architecture in **Microsoft Entra ID**, aligning identity controls with user personas, risk levels, and operational resilience.

---

## 2. Target Architecture & Persona Mapping

```mermaid
flowchart TD
    subgraph Identities["User Personas & Security Groups"]
        BG["Break Glass Admin 01<br/>(SG-VT-BreakGlass-Exclusions)"]
        ADM["Ion Admin - Auth Admin<br/>(SG-VT-IT-Admins)"]
        FIN["Ana Finance<br/>(SG-VT-Pilot-Passwordless)"]
        USR["Mihai User<br/>(SG-VT-Pilot-SSPR)"]
    end

    subgraph Controls["Entra ID Authentication & Policy Controls"]
        CA["Conditional Access: CA01<br/>Phishing-Resistant MFA Strength"]
        FIDO["Passkeys / FIDO2<br/>(Device-bound in Authenticator)"]
        SSPR["Self-Service Password Reset<br/>(2-Factor: Authenticator + Email OTP)"]
        LEGACY["SMS & Voice MFA<br/>(Disabled)"]
    end

    BG -.->|"Explicitly Excluded"| CA
    ADM -->|"Enforced"| CA --> FIDO
    FIN -->|"Passwordless Sign-in"| FIDO
    USR -->|"Self-Service Recovery"| SSPR
```

### Identity Governance Design Decisions
* **Operational Resilience (Break-Glass Account):** Created a dedicated cloud-only emergency access account (`breakglass01`) assigned `Global Administrator` and isolated in `SG-VT-BreakGlass-Exclusions` to prevent administrative lockout from misconfigured Conditional Access policies.
* **Least Privilege Administration:** Assigned the scoped `Authentication Administrator` role to IT support/admin test accounts (`Ion Admin`) instead of standing `Global Administrator` privileges.
* **Group-Based Policy Targeting:** Enforced all policies via dedicated security groups (`SG-VT-*`) rather than individual user assignments to support phased rollouts and enterprise scalability.

---

## 3. Implementation Phases & Validation

### Phase 1: IAM Baseline & Security Defaults Migration
* Disabled legacy **Security Defaults** to enable granular policy enforcement.
* Provisioned persona-based test accounts and security groups (`SG-VT-BreakGlass-Exclusions`, `SG-VT-IT-Admins`, `SG-VT-Pilot-Passwordless`, `SG-VT-Pilot-SSPR`).

![Entra Security Groups](screenshots/01-entra-security-groups.png)

### Phase 2: Phishing-Resistant MFA & Deprecating Weak Factors
* **Authentication Methods Policy:** Disabled **SMS** and **Voice call** (aligning with Microsoft's February 2027 deprecation timeline) and enabled **Passkeys (FIDO2)** alongside **Microsoft Authenticator** with Number Matching, application name, and geographic location context.
* **Conditional Access (`CA01-Admins-Require-PhishingResistant-MFA`):** Enforced `Phishing-resistant MFA` Authentication Strength for `SG-VT-IT-Admins` across all cloud resources, excluding `SG-VT-BreakGlass-Exclusions`.
* **Policy-as-Code:** Exported the active Conditional Access policy configuration to [`policies-json/CA01-Admins-Require-PhishingResistant-MFA.json`](policies-json/CA01-Admins-Require-PhishingResistant-MFA.json).

![Authentication Methods Policy](screenshots/02-authentication-methods-policy.png)
![Conditional Access Policy](screenshots/03-ca01-phishing-resistant-policy.png)

### Phase 3: Passwordless Rollout with Device-Bound Passkeys (FIDO2)
* Registered a **device-bound Passkey** inside Microsoft Authenticator (iOS) for the Finance pilot persona (`Ana Finance`).
* Validated end-to-end passwordless authentication (`Zero Password` flow) and verified cryptographic authentication telemetry in **Entra ID Sign-in Logs** (`Authentication Method: Passkey (device-bound)`).

![Passkey Registration](screenshots/04-ana-passkey-registration.png)
![Sign-in Logs Verification](screenshots/05-signin-logs-passkey-verified.png)

### Phase 4: Reducing Help Desk Load via Self-Service Password Reset (SSPR)
* Enabled **SSPR** for `SG-VT-Pilot-SSPR` with **Combined Registration** (`Require users to register when signing in = Yes`).
* Configured a **2-method verification policy** combining **Microsoft Authenticator** push notifications and **Email OTP**.
* Tested self-service recovery end-to-end and verified the `Reset password (self-service)` event in **Entra ID Audit Logs**.

![SSPR Audit Log](screenshots/06-sspr-audit-log.png)

---

## 4. Workload Identity Security Architecture (Design Extension)
To eliminate hardcoded credentials (*Client Secrets*) in internal applications and AI workloads accessing Azure resources:
* **Recommended Pattern:** Replace App Registration client secrets with **Microsoft Entra Managed Identities** (System-assigned for single-resource lifecycles; User-assigned for shared microservices).
* **Authorization:** Grant granular **Azure RBAC** permissions (e.g., *Storage Blob Data Reader*) directly to the Managed Identity's Service Principal, leveraging the Azure Instance Metadata Service (IMDS) for automatic short-lived token acquisition with zero secret rotation overhead.

---

## 5. Key Security & Operational Outcomes
* **Eliminated AiTM Phishing Risk** for privileged accounts via FIDO2/Passkey authentication strength enforcement.
* **Reduced Authentication Friction** for finance users through biometric passwordless sign-ins.
* **Lowered Help Desk Ticket Volume** by enabling secure, audited 2-factor self-service password resets.
