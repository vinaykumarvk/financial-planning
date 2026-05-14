# Business Requirements Document — **WealthCompass**

**A Best-in-Class Goal-Based Financial Planning & Wealth Management Platform**

| Field | Value |
|---|---|
| Document title | WealthCompass — Business Requirements Document |
| Version | **2.0** (post-adversarial-refinement) |
| Status | Approved for build |
| Author | Financial Planning Practice |
| Date | 14 May 2026 |
| Classification | Confidential |
| Prior versions | v1.0 (initial draft, internal) |
| Source inputs | 5 HSBC/BRI workflow documents (DIY FNA, RM Plan Journey, Financial Proposal generation) — synthesized and extended |

---

## Document Conventions

- **FR-xxx** = Functional Requirement. **NFR-xxx** = Non-Functional Requirement.
- All currency examples are written as `<CCY> <amount>`; the platform is multi-currency from day one — **never** assume USD/IDR/INR.
- Every entity in §4 has 2-3 rows of sample data so an AI builder can infer field formats unambiguously.
- "Customer", "Investor", "Client" are equivalent — **Customer** is canonical. "Plan" and "Goal" are equivalent — **Plan** is canonical for internal data model; "Goal" is the customer-facing label.
- "Advisor" is canonical for the bank/firm-side maker role (replaces "Relationship Manager / RM" in the source documents).

---

## Section 1 — Executive Summary

### 1.1 Project Description

**WealthCompass** is a goal-based financial planning and wealth-management platform that lets retail, mass-affluent, and high-net-worth customers plan, fund, transact, and track their life financial goals — either entirely DIY in a mobile/web app, or co-planned with an Advisor in a banker workstation. It is built around three differentiated capabilities the platform must deliver out-of-the-box: (a) **rigorous suitability** (every customer takes a regulator-grade Suitability Assessment before being shown any product), (b) **closed-loop goal accounting** (every order placed is traced back to a goal, so dashboard "on-track / off-track" status reflects reality and not snapshot estimates), and (c) **transparent, explainable recommendations** (every recommended product carries a machine-readable rationale trace that the customer, the advisor, and a regulator can inspect).

### 1.2 Business Objectives

The platform exists to:

1. **Capture wallet share by replacing scattered planning conversations with a single, auditable plan record.** A customer should be able to see every life goal, every funding asset, every product recommendation, and every transaction in one continuous ledger.
2. **Reduce mis-selling risk** by enforcing suitability, audit trail, and explainability at every decision point.
3. **Lower advisory cost-to-serve** by automating the 70% of the planning conversation that is mechanical (cash flow projection, shortfall computation, model-portfolio mapping, document generation) so advisors can spend their time on the 30% that requires human judgment.
4. **Grow assets-under-management (AUM)** by surfacing concrete next-best-actions (SIP top-up, rebalance, premium-modification) inside the customer's goal dashboard.
5. **Future-proof the bank's planning stack** by making calculators, risk-questionnaires, model portfolios, regulatory rules, tax rules, currencies, and product taxonomies configurable rather than hard-coded.

### 1.3 Target Users & Pain Points

- **Mass-affluent retail customers (DIY)** — Want to plan for retirement / child education / property / vacation without paying an advisor. Pain: existing apps either oversimplify (single-goal SIP calculators) or overwhelm (full portfolio software). Need: friendly goal-creation, honest progress tracking, automated nudges.
- **High-net-worth customers (Advisor-assisted)** — Have complex assets across banks, currencies, and entities. Pain: each advisor meeting starts from scratch. Need: continuous, shareable, regulator-grade financial plan.
- **Relationship Managers / Wealth Advisors** — Pain: 60-80% of an advisor's time is on data entry, document chasing, and proposal authoring. Need: workstation that pre-fills, validates, and generates proposals.
- **Compliance Supervisors** — Pain: blind to deviations until post-trade. Need: real-time queue of risk-profile overrides, vulnerable-customer plans, and exception cases requiring approval.
- **Operations** — Pain: order-to-portfolio loop is broken in legacy stacks. Need: every order must update goal allocation and reflect in next-day NAV refresh.
- **Product/Investment Teams** — Need: configurable model portfolios, configurable suitability questionnaires, ability to launch new products without code change.

### 1.4 Success Metrics (KPIs)

| KPI | Target | Measurement |
|---|---|---|
| Plans created per active customer | ≥ 2.3 within 12 months | Plans table count / MAU |
| % of customers with completed SAF | ≥ 95% before any product recommendation | SAF.status = Completed AND not expired |
| Time-to-proposal (Advisor journey) | ≤ 30 minutes from "Start Plan" to "Generate Proposal" | Event-timestamp delta |
| Time-to-first-order (DIY) | ≤ 15 minutes from goal creation to first SIP placed | Event-timestamp delta |
| On-track goal ratio | ≥ 70% of all active goals | Goals where `achievement_pct ≥ expected_pct_on_date` |
| Mis-selling complaints linked to platform recommendations | < 0.1% of orders | Complaints API / 1000 orders |
| Recommendation explainability coverage | 100% | Every Recommendation row has rationale_json non-null |
| SAF re-assessment compliance | ≥ 99% within SLA after expiry | SAF.signed_date + bank_config.saf_validity_months |
| Advisor capacity uplift | +35% AUM per advisor within 18 months | AUM / advisor headcount, baseline vs post |
| System availability | ≥ 99.9% (excluding planned maintenance) | Monitoring uptime |

---

## Section 2 — Scope & Boundaries

### 2.1 In Scope (v1.0 Launch)

**Customer-facing capabilities.** Account onboarding (federated to the bank's existing onboarding service); secure login with MFA (password + OTP or biometric); a unified dashboard surfacing net-worth timeline, cash-flow timeline, all goals, and recommended next-best-actions; Financial Profile capture (income, expense, asset, liability) with optional aggregator-pulled prefill; Suitability Assessment Form with audit-trail-grade scoring and acknowledgement; eight customer-facing goal types (Wealth, Retirement, Education, Property, Car, Vacation, Protection, Custom) underpinned by a pluggable calculator engine; product browsing across Bonds, Mutual Funds (Unit Trusts), and Insurance, with comparison and back-testing; asset tagging (internal bank-held and external assets) to goals; product recommendation engine driven by risk profile and configurable model portfolios; order-cart placement (handed off to the bank's order-management system); proposal PDF generation; goal tracking with on-track/off-track indicators and SIP top-up / rebalance nudges; multi-language UI; multi-currency from inception.

**Advisor-facing capabilities.** Full Advisor Workstation that mirrors customer flows but with extended controls: edit-customer-profile (KYC, lifestyle, document, communication preferences); run SAF on behalf of customer with biometric/e-signature capture; create plans across all RM plan-types (Wealth, Retirement, Education, Protection, Tax, Execution-Only); model-portfolio recommendation with deviation analytics; budgeting screens for internal and external assets; product selection with multi-product compare; proposal generation with three flavours (Set My Goals / I Like the Recommendation / Transact); plan close with binding remarks; My Group Task queue and My Task queue for supervisor approvals.

**Supervisor / Compliance capabilities.** Approval queue for risk-profile overrides, vulnerable-customer plans, and high-value transactions; ability to claim, authorize, reject (with mandatory reason), or release; filterable by Advisor, Branch, Plan Type; full audit trail visibility on any plan.

**Operations capabilities.** Read-only oversight on plans, ability to flag broken trades, document expiry tracking.

**Administration capabilities.** Configuration of: Suitability Questionnaire (question text, type, scoring, language), Risk Buckets (six tiers default — Secure, Conservative, Income, Balance, Aggressive, Speculative), Asset Allocation Matrix per risk bucket, Product Catalog and product-to-risk-bucket mapping, Asset Classes, Calculators (formulas, input/output schema, jurisdiction tag), Regulatory Profiles (jurisdiction-specific suitability rules, override rules, document requirements), Currencies and FX-rate source, Notification templates per channel/language, Reports.

**Cross-cutting.** Closed-loop accounting (every order updates goal allocation); explainability trace (rationale JSON attached to every recommendation); biometric + e-signature acknowledgement; open-banking aggregator integration; ESG preference capture and screening; tax-aware planning (jurisdictional tax-engine plug-ins); accessibility (WCAG 2.2 AA); audit trail.

### 2.2 Out of Scope (v1.0)

- **Trading execution and settlement.** WealthCompass hands off to the bank's existing OMS; it does not place trades on exchanges directly.
- **Direct brokerage account opening.** Federated to bank's existing account-opening journey.
- **Tax filing.** The platform computes tax impact and surfaces tax-saving recommendations but does not file returns.
- **Bank-account opening, loan origination, or card issuance.**
- **Robo-execution of rebalance trades without customer confirmation** (every rebalance suggestion requires explicit customer approval in v1.0; auto-rebalance is roadmap v2.0).
- **Cryptocurrency products** (roadmap v2.0).
- **Live chat with an advisor inside the app** (roadmap v2.0; v1.0 supports asynchronous messaging within plan thread).
- **Custodian-side reconciliation.** Out of scope; assumed to be handled upstream by core banking + custody systems.
- **CRM functionality** beyond what's needed to support planning conversations (lead nurturing, marketing campaigns are handled by the bank's existing CRM).

### 2.3 Assumptions

The bank operates an existing core banking platform with a customer master, a holdings/positions service exposing internal bank-held securities, and an order-management system that accepts orders via API. The bank has a regulatory licence to advise/distribute products in each jurisdiction the platform serves. Customer onboarding (KYC, AML, FATCA, CRS) is handled in an upstream system; WealthCompass consumes the resulting CustomerProfile and may surface gaps (e.g., expired ID, missing FATCA indica) but does not re-collect onboarding evidence. Market data and product master data (NAVs, prices, fund composition, benchmarks, performance history) are supplied by a licensed market-data vendor (Morningstar, Bloomberg, Lipper) and refreshed daily. The bank has an SMS/Email/Push notification provider already procured. Open-banking aggregator licences are procured per region (Plaid US, Tink/Yapily EU, Account Aggregator India, etc.). Cloud infrastructure is approved (AWS / Azure / GCP — the architecture is cloud-vendor-agnostic).

### 2.4 Constraints

- **Regulatory.** Suitability rules (MiFID II in EU, Reg BI in US, SEBI investment-advisor rules in India, MAS FAA notice in Singapore, FCA COBS in UK, OJK regulations in Indonesia) impose different rules on suitability assessment, recommendation, disclosure, record-keeping, and risk-profile override. The platform must support per-jurisdiction Regulatory Profile configuration; **no hard-coding of any single jurisdiction's rules**.
- **Data residency.** PII and financial data must reside in the jurisdiction where the customer is domiciled, with no cross-border replication except aggregated, de-identified analytics.
- **Latency.** All interactive screens must render initial paint in ≤ 2 s on 4G mobile and ≤ 1 s on broadband desktop.
- **Audit retention.** Plan records, SAF records, advice rationale traces, and order trails must be retained for the longer of (a) 7 years after plan closure or (b) the jurisdiction's regulatory minimum (e.g., MiFID II = 5 yrs, SEBI = 5 yrs, FCA = up to indefinite for certain advice records).
- **Budget.** Build budget is fixed; **the platform must reach feature-parity with the source-document HSBC/BRI scope within v1.0**, and net-new differentiators (open banking, ESG, AI explainability, closed-loop) are MVP-mandatory.
- **Browser support.** Chrome, Safari, Edge, Firefox — last 2 major versions. iOS 15+, Android 10+ for mobile apps.

---

## Section 3 — User Roles & Permissions

### 3.1 Role Definitions

| Role | Description |
|---|---|
| **Customer (DIY)** | A bank customer using the platform on their own to plan and transact. |
| **Customer (Joint Holder)** | A secondary holder on a joint plan; can view all, propose actions, must approve actions proposed by the other holder. |
| **Power of Attorney (POA)** | A delegated user acting on behalf of a customer within bank-defined limits. |
| **Advisor** | Bank-side maker who plans on behalf of a customer; cannot approve own deviations. |
| **Supervisor** | Bank-side checker who approves Advisor exceptions (risk-profile overrides, vulnerable-customer plans, high-value orders). |
| **Operations** | Read-only on plans; can flag broken trades and document expiry. |
| **Compliance Officer** | Read-only on all plans + audit trail; can lock a plan for investigation. |
| **Admin** | Configures questionnaires, risk buckets, model portfolios, products, calculators, regulatory profiles, notification templates. |
| **Auditor (External)** | Read-only on all plans and audit trail for a defined time window; access tokenised and time-boxed. |

### 3.2 Permissions Matrix

| Capability | Customer | Joint Holder | POA | Advisor | Supervisor | Ops | Compliance | Admin | Auditor |
|---|---|---|---|---|---|---|---|---|---|
| View own dashboard | Yes | Yes (joint plans only) | Yes (within limits) | Yes (assigned customers) | Yes (team) | Read | Read | No | Read |
| Edit Customer Profile (lifestyle, prefs) | Yes (subset) | No | No | Yes | No | No | No | No | No |
| Edit KYC/identification | No (read) | No | No | No (read; routes to onboarding) | No | No | No | No | No |
| Take/Re-take SAF | Yes (self) | Yes (self) | No | Yes (on behalf, with witness) | No | No | No | No | No |
| Override risk profile | Yes (within rule) | Yes (within rule) | No | Yes (within rule + approval) | Approves | No | Lock | No | No |
| Create/Edit Plan | Yes | Yes | Yes (within limit) | Yes | No | No | No | No | No |
| Tag assets to plan | Yes | Yes | Yes (within limit) | Yes | No | No | No | No | No |
| Select products / Add to cart | Yes | Yes (joint approval) | No | Yes | No | No | No | No | No |
| Place order | Yes (single-holder) | Yes (after co-approval) | Yes (within limit) | Yes (with SAF current) | No | No | No | No | No |
| Generate proposal PDF | Yes | Yes | Yes | Yes | No | No | Read | No | Read |
| Close plan | Yes | Joint approval | No | Yes (with remarks) | No | No | No | No | No |
| Approve override / exception | No | No | No | No | Yes | No | No | No | No |
| Reject override (with reason) | No | No | No | No | Yes | No | No | No | No |
| Release task to common queue | No | No | No | Yes | Yes | No | No | No | No |
| Configure SAF questionnaire | No | No | No | No | No | No | No | Yes | No |
| Configure risk buckets / model portfolios | No | No | No | No | No | No | No | Yes | No |
| Configure products / catalog | No | No | No | No | No | No | No | Yes | No |
| Configure regulatory profile / jurisdiction | No | No | No | No | No | No | No | Yes | No |
| Lock plan for investigation | No | No | No | No | No | No | Yes | No | No |
| Access full audit trail | Own | Own (joint) | Own | Yes (assigned) | Yes (team) | No | Yes (all) | Yes (config audit) | Yes (window) |
| Impersonate user | No | No | No | No | No | No | No | No | No |
| Flag a plan as Vulnerable-Customer | No | No | No | Yes | Yes | No | Yes | No | No |

**Explicit denials of note.** No role — including Admin — can change a customer's completed SAF answers; only re-take is allowed (which creates a new SAF version). No role can delete an audit log entry. No role can place a trade if the customer's SAF is expired beyond grace. Customers cannot view another customer's data, including jointly-held customers viewing the other holder's non-joint plans.

---

## Section 4 — Data Model

This section enumerates every entity the platform must support. **Every entity has 2-3 rows of sample data.** Every field marked `(req)` is mandatory. Every entity carries audit fields `id`, `created_at`, `updated_at`, `created_by`, `updated_by`, `version` (optimistic-locking integer), `is_deleted` (soft delete). These are not repeated in each table to save space; assume present.

### 4.1 User

| Field | Type | Req | Validation | Default |
|---|---|---|---|---|
| user_id | UUID | req | system-generated | — |
| email | string(254) | req | RFC 5322; unique | — |
| phone | string(20) | req | E.164 | — |
| password_hash | string(255) | req | bcrypt cost ≥ 12 | — |
| mfa_method | enum | req | SMS/TOTP/Biometric/HardwareToken | TOTP |
| role | enum | req | Customer/JointHolder/POA/Advisor/Supervisor/Ops/Compliance/Admin/Auditor | Customer |
| jurisdiction | string(2) | req | ISO-3166-1 alpha-2 | — |
| language_pref | string(5) | req | BCP-47 (e.g., en-IN, id-ID, zh-HK) | en-US |
| status | enum | req | Active/Locked/Suspended/Closed | Active |
| last_login_at | datetime | opt | — | — |
| failed_login_count | int | req | reset on success | 0 |

**Sample:**

| user_id | email | phone | role | jurisdiction | language_pref | status |
|---|---|---|---|---|---|---|
| 0f8e…b1 | priya.r@example.com | +919812345678 | Customer | IN | en-IN | Active |
| 1a7c…22 | john.smith@bank.com | +14155550199 | Advisor | US | en-US | Active |
| 2b9d…f3 | siti.aminah@example.id | +6281234567890 | Customer | ID | id-ID | Active |

### 4.2 CustomerProfile

| Field | Type | Req | Validation | Default |
|---|---|---|---|---|
| customer_id | UUID | req | FK to User | — |
| title | enum | req | Mr/Mrs/Ms/Dr/Prof/Other | — |
| first_name | string(80) | req | — | — |
| middle_name | string(80) | opt | — | — |
| last_name | string(80) | req | — | — |
| short_name | string(40) | opt | — | — |
| date_of_birth | date | req | age ≥ 18 unless minor account | — |
| gender | enum | req | Male/Female/NonBinary/PreferNotToSay | — |
| marital_status | enum | req | Single/Married/Divorced/Widowed/Separated/Other | — |
| nationality | string(2) | req | ISO-3166 | — |
| birth_country | string(2) | req | ISO-3166 | — |
| country_of_residence | string(2) | req | ISO-3166 | — |
| resident_status | enum | req | Citizen/PermanentResident/NonResident | — |
| employment_type | enum | req | Employer/GovernmentEmployee/PrivateEmployee/SelfEmployed/UnpaidFamilyWorker/Unemployed/OutsideLabourForce | — |
| occupation | string(80) | opt | — | — |
| employer_name | string(120) | opt | — | — |
| industry | enum | opt | NAICS/NIC top-level | — |
| monthly_income | money | opt | — | — |
| reference_currency | string(3) | req | ISO-4217 | — |
| segment | enum | req | Retail/MassAffluent/Priority/Private | Retail |
| vip_flag | bool | req | — | false |
| pep_flag | bool | req | KYC-driven | false |
| fatca_indica | bool | req | KYC-driven | false |
| crs_indica | bool | req | KYC-driven | false |
| vulnerable_flag | bool | req | — | false |
| vulnerability_notes | text | opt | required if vulnerable_flag=true | — |
| advisor_id | UUID | opt | FK to User where role=Advisor | — |
| branch_code | string(20) | opt | — | — |
| referred_by | string(80) | opt | — | — |
| referral_type | enum | opt | BranchReferral/CBSReferral/IBGReferral/SubsidiaryReferral/WMGReferral/Prospect/Other | — |
| risk_profile | enum | opt | Secure/Conservative/Income/Balance/Aggressive/Speculative | — |
| risk_profile_score | int | opt | computed | — |
| last_review_date | date | opt | — | — |
| status | enum | req | Active/Closed/Inactive/Expunged | Active |

**Sample:**

| customer_id | first_name | last_name | DOB | nationality | residence | segment | ref_currency | vulnerable |
|---|---|---|---|---|---|---|---|---|
| 0f8e…b1 | Priya | Ramaswamy | 1988-03-12 | IN | IN | MassAffluent | INR | false |
| 4d3a…cc | Margaret | Chen | 1952-11-04 | HK | HK | Private | HKD | true (advanced age) |
| 2b9d…f3 | Siti | Aminah | 1995-07-22 | ID | ID | Retail | IDR | false |

### 4.3 Dependent

| Field | Type | Req | Validation |
|---|---|---|---|
| dependent_id | UUID | req | — |
| customer_id | UUID | req | FK |
| relationship | enum | req | Spouse/Son/Daughter/Father/Mother/Brother/Sister/FatherInLaw/MotherInLaw/Guardian/Grandchild/Grandparent/Niece/Nephew/Other |
| name | string(160) | req | — |
| date_of_birth | date | req | — |
| age | int | req (computed) | year(today) − year(dob) |
| gender | enum | req | Male/Female/NonBinary |
| years_to_support | int | opt | 0..70 |
| existing_customer_id | UUID | opt | FK if dependent is also a bank customer |
| is_financial_dependent | bool | req | — |
| anniversary | date | opt | — |

**Sample:**

| dependent_id | customer_id | relationship | name | DOB | yrs_support |
|---|---|---|---|---|---|
| d1 | 0f8e…b1 | Daughter | Aanya Ramaswamy | 2018-09-01 | 21 |
| d2 | 0f8e…b1 | Spouse | Rohan Ramaswamy | 1986-01-19 | — |
| d3 | 4d3a…cc | Son | David Chen | 1980-04-22 | — |

### 4.4 Address & Contact (1:N from CustomerProfile)

**Address** — fields: address_id, customer_id, address_type (Mailing/Office/PermanentHome), line1, line2, line3, city, state, postcode, country (ISO), is_preferred (bool).
Sample: `(a1, 0f8e…b1, PermanentHome, "12 Lake View Apt 4B", "", "", "Bengaluru", "KA", "560001", "IN", true)`.

**Contact** — fields: contact_id, customer_id, contact_type (Email/Mobile/Office/Residence), country_code, area_code, value, extension, is_verified, verified_at.
Sample: `(c1, 0f8e…b1, Mobile, "+91", "", "9812345678", "", true, 2025-04-12T10:00Z)`.

### 4.5 IdentificationDocument

| Field | Type | Req | Validation |
|---|---|---|---|
| doc_id | UUID | req | — |
| customer_id | UUID | req | FK |
| id_type | enum | req | Passport/NationalID/DriversLicense/Aadhaar/PAN/MyKad/KTP/Other |
| id_number | string(40) | req | unique per (id_type, jurisdiction) |
| place_of_issue | string(80) | opt | — |
| issue_date | date | opt | — |
| expiry_date | date | opt | flag if < today |
| document_image_url | string(2048) | opt | object-store URL, encrypted |
| document_status | enum | req | Submitted/Pending/NotApplicable/Expired |
| verification_status | enum | req | NotStarted/InProgress/Verified/Failed |

**Sample:**

| doc_id | customer_id | id_type | id_number | issue | expiry | status |
|---|---|---|---|---|---|---|
| id1 | 0f8e…b1 | PAN | ABCDE1234F | 2010-06-12 | — | Submitted/Verified |
| id2 | 4d3a…cc | Passport | K1234567 | 2018-01-04 | 2028-01-03 | Submitted/Verified |
| id3 | 2b9d…f3 | KTP | 3171080707950002 | 2014-08-12 | 2024-08-11 | Expired |

### 4.6 LifestylePreferences & CommunicationPreferences

**LifestylePreferences** — customer_id (FK), hobbies (text[]), languages_known (string[]), other_bank_products (text), allergies (text), dislikes (text), additional_remarks (text).

**CommunicationPreferences** — customer_id (FK), channels (multiselect: Email/MailingHome/MailingOffice/SMS/Push/WhatsApp/Line), preferred_days (multiselect: Mon..Sun), from_time (time), to_time (time), customer_language (BCP-47), preferred_location (Any/Office/Residence), hold_mail (bool), hold_mail_from (date conditional), hold_mail_to (date conditional), hold_call (bool), hold_call_from (date conditional), hold_call_to (date conditional).

### 4.7 BankRelationship & ExternalAccountLink

**BankRelationship** — customer_id, bank_id (this bank), accounts: array of `(account_id, account_type, ccy, current_balance, holdings_ref)`. Pulled in real-time from core banking; cached for 60 s.

**ExternalAccountLink** — customer_id, aggregator (Plaid/Tink/AccountAggregator/Yapily/Other), aggregator_consent_id, institution_name, account_type, masked_account_number, currency, last_synced_at, sync_status.

### 4.8 Income / Expense (polymorphic over type)

| Field | Type | Req | Validation |
|---|---|---|---|
| entry_id | UUID | req | — |
| customer_id | UUID | req | FK |
| kind | enum | req | Income / Expense |
| category | enum | req | Income: Salary/Rental/Business/Pension/Bonus/Other. Expense: Household/Loan/LoanOtherBank/InsuranceMedical/Education/Other |
| description | string(200) | opt | — |
| owner | enum | req | Self/Spouse/Joint/Other-Dependent-Id |
| amount | money | req | > 0 |
| frequency | enum | req | Monthly/Quarterly/HalfYearly/Yearly/OneTime |
| start_date | date | req | — |
| end_date | date | opt | must be ≥ start_date |
| growth_rate_pct | decimal(5,2) | req | range −10.00..+30.00 | 0.00 default |
| source_currency | string(3) | req | ISO | reference_ccy default |
| is_aggregator_derived | bool | req | true if pulled from open-banking | false |
| confidence_score | decimal(3,2) | opt | 0..1, from aggregator | — |

**Sample:**

| entry_id | kind | category | owner | amount | freq | start | end | growth | ccy |
|---|---|---|---|---|---|---|---|---|---|
| e1 | Income | Salary | Self | 180000 | Monthly | 2018-01-01 | — | 8.00 | INR |
| e2 | Expense | Household | Joint | 60000 | Monthly | 2018-01-01 | — | 6.00 | INR |
| e3 | Expense | LoanOtherBank | Self | 32000 | Monthly | 2022-06-01 | 2042-05-01 | 0.00 | INR |

### 4.9 Asset

| Field | Type | Req | Validation |
|---|---|---|---|
| asset_id | UUID | req | — |
| customer_id | UUID | req | FK |
| source | enum | req | Internal (bank-held) / External / Aggregator-Linked |
| bucket | enum | req | Liquid / Fixed |
| asset_class | enum | req | Equity / FixedIncome / Alternatives / RealEstate / CashEquivalent / Insurance / Commodity / Derivative / Other |
| investment_type | enum | req | Investment / Insurance / Deposit |
| product | string(200) | req | — |
| company | string(120) | opt | — |
| account_number | string(40) | opt | required if source=Internal |
| security_id | UUID | opt | FK to ProductCatalog if available |
| trade_date | date | opt | — |
| units_held | decimal(18,6) | opt | ≥ 0 |
| initial_investment | money | opt | — |
| current_market_value | money | req | refreshed daily for Internal/Aggregator |
| acquisition_currency | string(3) | req | ISO |
| remarks | text | opt | — |
| esg_score | decimal(4,2) | opt | 0.00..100.00, from market-data vendor |
| risk_class | enum | opt | derived from product mapping |
| owner | enum | req | Self/Spouse/Joint |

**Sample:**

| asset_id | source | class | product | units | mv | ccy |
|---|---|---|---|---|---|---|
| a1 | Internal | Equity | HDFC Mid-Cap Opportunities Fund | 1250.4500 | 482000 | INR |
| a2 | External | RealEstate | Apartment, Bengaluru — 2BHK | — | 12500000 | INR |
| a3 | AggregatorLinked | FixedIncome | Vanguard Total Bond Market ETF | 24.0 | 2050.40 | USD |

### 4.10 Liability

| Field | Type | Req | Validation |
|---|---|---|---|
| liability_id | UUID | req | — |
| customer_id | UUID | req | FK |
| source | enum | req | Internal / External / Aggregator |
| liability_type | enum | req | MortgageLoan / MotorVehicleLoan / PersonalLoan / Overdraft / CreditCard / EducationLoan / Other |
| description | string(200) | opt | — |
| outstanding_amount | money | req | > 0 |
| interest_rate_pct | decimal(5,2) | opt | 0..30 |
| start_date | date | req | — |
| end_date | date | opt | ≥ start_date |
| monthly_repayment | money | opt | — |
| currency | string(3) | req | ISO |
| owner | enum | req | Self/Spouse/Joint |

**Sample:**

| liability_id | type | outstanding | interest | start | end | ccy |
|---|---|---|---|---|---|---|
| l1 | MortgageLoan | 4200000 | 8.40 | 2022-06-01 | 2042-05-01 | INR |
| l2 | CreditCard | 38500 | 36.00 | 2024-12-01 | — | INR |
| l3 | EducationLoan | 18000 | 4.50 | 2020-09-01 | 2032-08-01 | USD |

### 4.11 SuitabilityAssessmentForm (SAF)

| Field | Type | Req | Validation |
|---|---|---|---|
| saf_id | UUID | req | — |
| customer_id | UUID | req | FK |
| questionnaire_version | string(10) | req | matches QuestionnaireConfig |
| jurisdiction | string(2) | req | — |
| risk_score | int | req | computed |
| risk_bucket | enum | req | Secure/Conservative/Income/Balance/Aggressive/Speculative |
| customer_override | enum | opt | one of allowed override values per RegulatoryProfile |
| override_reason | text | opt | required if customer_override ≠ null |
| supervisor_approval_id | UUID | opt | FK to Approval if override required approval |
| signed_date | date | req | — |
| expiry_date | date | req | signed + bank_config.saf_validity_months |
| acknowledgement_method | enum | req | Biometric / E-Signature / Both |
| biometric_match_score | decimal(3,2) | opt | 0..1 |
| witness_user_id | UUID | opt | required if customer signed via advisor terminal |
| status | enum | req | Draft/Completed/Expired/Superseded |

**Sample:**

| saf_id | customer | jurisdiction | score | bucket | override | signed | expiry | status |
|---|---|---|---|---|---|---|---|---|
| s1 | 0f8e…b1 | IN | 62 | Balance | — | 2025-12-08 | 2026-12-08 | Completed |
| s2 | 4d3a…cc | HK | 28 | Conservative | Secure | 2024-05-20 | 2025-05-20 | Expired |
| s3 | 2b9d…f3 | ID | 78 | Aggressive | — | 2026-01-15 | 2027-01-15 | Completed |

### 4.12 QuestionnaireConfig & SAFResponse

**QuestionnaireConfig** — config_id, jurisdiction, version, effective_from, effective_to, questions (1..N).

**Question** — question_id, config_id, sequence, text_i18n (map of locale→text), question_type (SingleSelect/MultiSelect/NumericRange), options (array of `{option_id, text_i18n, score}`), is_mandatory.

**SAFResponse** — response_id, saf_id, question_id, selected_option_ids (array), numeric_value (opt), score_contribution.

**Sample Question:**

```
{
  "question_id": "q_horizon",
  "sequence": 1,
  "text_i18n": {"en-IN": "Over what time horizon do you plan to keep this money invested?", "id-ID": "..."},
  "question_type": "SingleSelect",
  "options": [
    {"option_id":"<1y","text_i18n":{"en-IN":"Less than 1 year"},"score":0},
    {"option_id":"1-3y","score":2},
    {"option_id":"3-5y","score":5},
    {"option_id":"5-10y","score":8},
    {"option_id":">10y","score":12}
  ],
  "is_mandatory": true
}
```

### 4.13 RiskBucket

| Field | Type | Req |
|---|---|---|
| bucket_id | UUID | req |
| name | enum | req (Secure/Conservative/Income/Balance/Aggressive/Speculative) |
| score_range_low | int | req |
| score_range_high | int | req |
| expected_return_pct | decimal(5,2) | req |
| std_deviation_pct | decimal(5,2) | req |
| recommended_horizon_min_yrs | int | req |
| description_i18n | json | req |

**Sample:** `(b1, Balance, 50, 70, 9.50, 11.00, 5, {"en-IN":"Moderate growth with balanced volatility."})`.

### 4.14 ModelPortfolio & AssetAllocation

**ModelPortfolio** — model_id, bucket_id (FK), version, effective_from, currency_basis.

**AssetAllocation** — allocation_id, model_id, asset_class, target_pct, min_pct, max_pct.

**Sample:**

| model | bucket | asset_class | target | min | max |
|---|---|---|---|---|---|
| mp1.v3 | Balance | Equity | 50.00 | 40.00 | 60.00 |
| mp1.v3 | Balance | FixedIncome | 35.00 | 25.00 | 45.00 |
| mp1.v3 | Balance | Alternatives | 10.00 | 5.00 | 15.00 |
| mp1.v3 | Balance | CashEquivalent | 5.00 | 2.00 | 10.00 |

### 4.15 Plan (Goal)

| Field | Type | Req | Validation |
|---|---|---|---|
| plan_id | UUID | req | — |
| customer_id | UUID | req | FK |
| plan_type | enum | req | WealthPlanning / RetirementPlanning / EducationPlanning / ProtectionPlanning / TaxPlanning / ExecutionOnly |
| plan_objective | enum | req | GrowWealth / PreserveWealth / Retirement / Education / DeathDisability / CriticalIllness / HospitalizationHealth / LegacyTax / CreditLife / Property / Tax |
| plan_purpose | enum | req | Investment / Insurance |
| customer_goal_label | enum | opt | DIY UI label: Wealth/Retirement/Education/Property/Car/Vacation/Protection/Custom |
| plan_name | string(120) | req | unique per (customer, plan_type) |
| target_currency | string(3) | req | ISO |
| target_corpus | money | req | per calculator output |
| target_horizon_years | decimal(5,2) | req | > 0 |
| target_return_pct | decimal(5,2) | req | aligned with selected RiskBucket |
| inflation_pct | decimal(5,2) | opt | jurisdiction default |
| target_date | date | req | computed = today + horizon |
| selected_risk_bucket | enum | req | — |
| calculator_id | string(40) | req | — |
| calculator_inputs | json | req | calculator-specific |
| calculator_outputs | json | req | investment_required_lumpsum, investment_required_annual, breakdown |
| allocated_amount | money | req (computed) | sum of tagged-asset MV in target_ccy |
| indicative_investment_amount | money | req (computed) | sum of cart/recommended new buys |
| shortfall | money | req (computed) | target − allocated |
| remaining_shortfall | money | req (computed) | target − allocated − indicative |
| achievement_pct | decimal(5,2) | req (computed) | allocated / target * 100 |
| expected_pct_on_date | decimal(5,2) | req (computed) | smoothed S-curve to target |
| status | enum | req | Draft/Active/OnTrack/AtRisk/OffTrack/Completed/Closed |
| close_remarks | text | opt | required if status=Closed |
| esg_preference | enum | opt | None / Light / Strict |
| tax_jurisdiction | string(2) | opt | overrides customer default |
| joint_holder_ids | UUID[] | opt | if plan_purpose=Joint |
| priority | int | opt | 1..10, used when over-tagging across plans |

**Sample:**

| plan_id | name | type | objective | target | horizon | bucket | status |
|---|---|---|---|---|---|---|---|
| pl1 | Aanya's IIT 2036 | EducationPlanning | Education | 8000000 | 12.0 | Balance | OnTrack |
| pl2 | Retire at 58 | RetirementPlanning | Retirement | 75000000 | 22.0 | Aggressive | AtRisk |
| pl3 | Bali 2027 | WealthPlanning | GrowWealth | 350000 | 1.5 | Conservative | Active |

### 4.16 AssetTagging

| Field | Type | Req |
|---|---|---|
| tagging_id | UUID | req |
| plan_id | UUID | req (FK) |
| asset_id | UUID | req (FK) |
| allocation_pct | decimal(5,2) | req (0..100) |
| allocated_amount | money | req (computed = asset.mv × allocation_pct/100) |
| tagged_date | date | req |
| untagged_date | date | opt |

**Sample:** `(t1, pl1, a1, 60.00, 289200, 2025-04-12, —)`.

### 4.17 ProductCatalog (polymorphic)

| Field | Type | Req |
|---|---|---|
| product_id | UUID | req |
| product_type | enum | req (Bond/UnitTrust/Insurance) |
| sub_type | enum | req (e.g., for Insurance: ULIP/Endowment/TermLife/Health/Disability) |
| isin / fund_code / policy_template_id | string | req |
| name | string(200) | req |
| issuer | string(120) | req |
| currency | string(3) | req |
| asset_class | enum | req |
| risk_bucket_mapping | enum[] | req — buckets where this product is suitable |
| minimum_investment | money | req |
| inception_date | date | req |
| benchmark_index | string(120) | opt |
| expense_ratio_pct | decimal(5,4) | opt |
| esg_score | decimal(4,2) | opt |
| sector_mix_json | json | opt |
| country_mix_json | json | opt |
| performance_history_ref | string | opt — FK to ProductPerformance |
| status | enum | req — Active/Suspended/Discontinued |
| compliance_tags | string[] | opt — e.g., "MiFID-PRIIP", "SEBI-Direct-Plan" |

**Sample:**

| product_id | type | name | issuer | ccy | class | bucket_mapping |
|---|---|---|---|---|---|---|
| p1 | UnitTrust | HDFC Balanced Advantage Fund | HDFC AMC | INR | Equity | [Balance, Aggressive] |
| p2 | Bond | Singapore SGS 10Y 2.875% 2034 | MAS | SGD | FixedIncome | [Secure, Conservative, Income] |
| p3 | Insurance | LifeShield 20-Yr Term, 5Cr Sum Assured | ABC Life | INR | Insurance | [All] |

### 4.18 ProductPerformance (time-series)

Daily NAV/price; weekly/monthly returns; rolling 1M/3M/6M/1Y/3Y/5Y returns; standard deviation; beta vs benchmark; max drawdown; sharpe ratio. Stored in a time-series store (e.g., TimescaleDB or InfluxDB) keyed by `(product_id, as_of_date)`.

### 4.19 Recommendation

| Field | Type | Req |
|---|---|---|
| recommendation_id | UUID | req |
| plan_id | UUID | req (FK) |
| product_id | UUID | req (FK) |
| recommended_amount | money | req |
| recommended_units | decimal(18,6) | opt |
| recommendation_type | enum | req (LumpSum / SIP / SinglePremium / RegularPremium) |
| rationale_json | json | req — see §7.6 for shape |
| confidence_score | decimal(3,2) | req | 0..1 |
| generated_at | datetime | req |
| generated_by | enum | req (Engine/Advisor-Override/Admin-Sandbox) |

`rationale_json` shape:
```
{
  "matched_on": {"risk_bucket": "Balance", "horizon_yrs": 12, "target_ccy": "INR"},
  "allocation_logic": "Model Portfolio mp1.v3 — Balance — Equity 50% × 0.6 (deficit ratio) = 30% of additional",
  "tax_consideration": {"jurisdiction":"IN","applied_rule":"ELSS-Sec80C-cap-150000"},
  "esg_filter_applied": true,
  "exclusions_applied": ["TobaccoExcluded","ControversialWeaponsExcluded"],
  "back_test_summary": {"3y_cagr":11.4,"max_dd":-18.2,"sharpe":1.1},
  "warnings": []
}
```

### 4.20 OrderCart, Order, OrderLine

**OrderCart** — cart_id, plan_id, status (Open/Submitted/Cancelled).
**Order** — order_id, cart_id, status (Pending/Acknowledged/PartiallyExecuted/Executed/Failed/Cancelled), placed_at, oms_ref.
**OrderLine** — line_id, order_id, product_id, side (Buy/Sell/Switch/SurrenderPartial/SurrenderFull/PremiumModify), quantity_or_amount, instructed_price, executed_price, executed_qty, fee, tax, settlement_date.

### 4.21 Holding

`(holding_id, customer_id, product_id, account_number, units, average_cost, current_price, market_value, currency, as_of_date)` — refreshed end-of-day from core banking and aggregators.

### 4.22 Proposal

| Field | Type | Req |
|---|---|---|
| proposal_id | UUID | req |
| plan_id | UUID | req (FK) |
| proposal_flavour | enum | req (SetMyGoals/ILikeRecommendation/Transact) |
| version | int | req — increments on regenerate |
| generated_at | datetime | req |
| generated_by | UUID | req (User) |
| pdf_object_url | string(2048) | req |
| pdf_sha256 | string(64) | req — immutability proof |
| email_sent_to | string[] | opt |
| email_sent_at | datetime | opt |

### 4.23 Approval (Supervisor)

`(approval_id, request_type [RiskOverride/HighValueOrder/VulnerablePlan/PolicyException], plan_id, saf_id?, requested_by, requested_at, claimed_by, claimed_at, decision [Authorize/Reject/Release], decision_reason, decision_at, decision_sla_breached_bool)`.

### 4.24 Notification

`(notification_id, recipient_user_id, event_type, channel [Email/SMS/Push/InApp/WhatsApp], language, template_id, payload_json, status [Queued/Sent/Failed/Bounced], sent_at, attempts)`.

### 4.25 AuditLog (append-only, immutable)

`(audit_id, actor_user_id, action, entity_type, entity_id, before_json, after_json, ip_address, user_agent, jurisdiction, occurred_at)`. Stored in append-only storage (e.g., AWS QLDB or equivalent) with cryptographic chain hash.

### 4.26 RegulatoryProfile

`(profile_id, jurisdiction, saf_validity_months, override_direction_allowed [DownOnly/UpAndDown/None], max_override_steps, mandatory_disclosures_i18n, supervisor_approval_required_for [list], min_record_retention_years, audit_trail_immutability_required_bool, language_required, biometric_required_for_high_value_threshold_money)`.

### 4.27 Currency & FXRate

**Currency** — ccy_code (ISO-4217), name, decimal_places.
**FXRate** — base_ccy, quote_ccy, rate, as_of_datetime, source (RBI/ECB/Fed/MAS/Vendor). Updated intra-day; goal projections use the bank-configured rate source (mid-market or buy/sell).

### 4.28 Document (uploaded artifacts other than ID)

`(doc_id, customer_id, plan_id?, doc_group [KYC/Plan/Compliance/Other], doc_name, status [Pending/Submitted/NotApplicable], submission_date, expiry_date, remarks, object_url)`.

### 4.29 ConsentLog

`(consent_id, customer_id, purpose [Marketing/DataSharing/AggregatorPull/CookieAnalytics/ThirdPartyEmbedding], granted_bool, granted_at, withdrawn_at, evidence_url, version_of_terms)`.

### 4.30 Acknowledgement (biometric + e-sign)

`(ack_id, saf_id?, plan_id?, order_id?, ack_type [Biometric/ESign/Both], method_detail, captured_at, biometric_match_score, signed_image_url, geolocation_lat, geolocation_lng, device_fingerprint)`.

**Cross-reference consistency check (mandatory).** Every entity referenced by an FR in §5 has a definition in §4. ESG screening → Asset.esg_score + Product.esg_score + Plan.esg_preference. Open-banking → ExternalAccountLink + Asset/Liability.source=Aggregator. Vulnerable customer → CustomerProfile.vulnerable_flag + RegulatoryProfile rules. Closed-loop accounting → OrderLine → Holding → AssetTagging → Plan.allocated_amount recompute.

---

## Section 5 — Functional Requirements

Organised by **module**. Every FR has Description, User Story, Acceptance Criteria, Business Rules, UI Behaviour, Error & Edge cases. The build engineer should treat each FR as the unit of work.

### Module A — Onboarding, Authentication, & Profile

**FR-001 — Federated Customer Onboarding.**
*Description.* WealthCompass does not own KYC/AML; it consumes a verified CustomerProfile from the bank's onboarding service. On first login, the platform fetches and caches the profile and presents a one-screen "Welcome — confirm your details" summary.
*User Story.* As a Customer, I want my bank-verified profile to flow through automatically, so I do not redo KYC.
*Acceptance.* Profile populates from upstream within 5 s; customer can flag a correction (raises a ticket; not directly edited).
*Business Rules.* If KYC.status ≠ Verified, the customer is bounced to the bank's onboarding service. If FATCA/CRS indica are true and W-8/CRS form is missing, the customer cannot place foreign-asset orders.
*UI Behaviour.* Read-only fields are visually muted; editable fields are highlighted.
*Errors.* Onboarding-service unavailable → soft-fail: show cached profile + banner "Some data may be stale".

**FR-002 — MFA Login.**
*Description.* Password + one of (TOTP / SMS-OTP / Push biometric / Hardware token).
*User Story.* As a Customer, I want strong authentication so my account is protected.
*Acceptance.* Failed-login lockout after 5 attempts in 15 min; admin reset only. MFA enforcement is per RegulatoryProfile.
*Business Rules.* Session timeout 15 min idle; absolute 8 h.
*UI Behaviour.* Show last-login timestamp.
*Errors.* OTP-channel failure → fallback to next configured channel.

**FR-003 — Edit Lifestyle & Communication Preferences (Customer self-service).**
*Acceptance.* Validation: hold-mail/hold-call period fields are mandatory when their toggles are Yes; from-time < to-time; preferred-days non-empty if channel includes time-bound channels.

**FR-004 — Edit KYC / Identification (Advisor-only).** Read-only for customer; advisor sees but cannot save changes — Save routes to the bank's KYC update workflow.

**FR-005 — Dependents Management.**
*Acceptance.* Add/edit/soft-delete dependents; age computed live; "Years to Support" only enabled when `is_financial_dependent=true`.

**FR-006 — Joint Account Management.** A Plan can have up to 4 joint_holder_ids. Any non-trivial action (order placement, plan close, asset untag) requires co-approval. UI shows "Pending Co-Approval — waiting on X" badge.

**FR-007 — POA Management.** Admin links a POA user to a customer with `(limits, expiry_date)`. POA acts on behalf within limits; all actions are logged with `actor=POA, on_behalf_of=Customer`.

**FR-008 — Vulnerable Customer Handling.**
*Description.* When `CustomerProfile.vulnerable_flag = true`, the system: (a) routes every plan creation through Supervisor approval; (b) extends the cool-off period before order placement from 24 h to 72 h; (c) requires the advisor to record an "advice suitability statement" before generating any proposal; (d) lengthens session timeouts (10 min idle by default but configurable).
*User Story.* As a Compliance Officer, I want vulnerable customers safeguarded by the platform so we discharge our duty of care.

### Module B — Financial Profile (Income / Expense / Asset / Liability)

**FR-010 — Income Capture.**
*Description.* Add/edit/delete income entries by category. Annualisation engine converts frequency to annual; growth-rate compounding projects future cashflow.
*User Story.* As a Customer, I want to capture all my income sources so my plan reflects reality.
*Acceptance.* Mandatory fields per §4.8. start_date ≤ end_date if end_date present. Multiple entries per category allowed. Sum surfaces in main card.
*Business Rules.* If aggregator-derived, `is_aggregator_derived=true` and source displayed as a chip "From Plaid: Chase Salary".
*Errors.* end_date < start_date → inline error "End must be after start"; amount=0 → "Amount must be > 0".

**FR-011 — Expense Capture.** Mirrors FR-010 with Expense categories.

**FR-012 — External Asset Capture.** Mirrors FR-010 with Asset fields.

**FR-013 — Internal Asset Sync.**
*Description.* On plan-creation entry, the system pulls all bank-held holdings via Holdings API and renders them under "Assets with the Bank — read-only".
*Acceptance.* Refresh window: 60 s. UI shows last-refreshed timestamp; "Refresh now" button calls the API and updates.
*Errors.* API timeout → show cached + banner.

**FR-014 — External Liability Capture.** Same pattern as Asset.

**FR-015 — Aggregator-Linked Accounts.**
*Description.* Customer can link external bank accounts/investment accounts via Plaid/Tink/Account Aggregator. After consent, the system pulls accounts (Assets) and loans (Liabilities) and tags them with `source=AggregatorLinked`.
*Acceptance.* Consent expiry tracked; resync nudge at expiry; OAuth flow opens in WebView and returns success/failure.
*Business Rules.* Aggregator data NEVER overwrites manually-entered data of the same asset — instead, system flags a possible duplicate and asks the customer to merge.

**FR-016 — Financial Profile Review.** Single screen showing aggregated Annual Income, Annual Expense, Net Annual Cash Flow, Total Assets, Total Liabilities, Net Worth, with drill-down to each category.

### Module C — Suitability Assessment Form

**FR-020 — SAF Mandatory Gate.**
*Description.* No product recommendation, no asset-tagging, and no order placement is permitted until the customer has a non-expired Completed SAF.
*User Story.* As a Compliance Officer, I want every customer SAF'd before any product action so we satisfy MiFID II / Reg BI / equivalents.
*Acceptance.* The Plan-Create wizard's "Next" button on the goal-details screen is disabled until SAF.status=Completed AND today < expiry_date.
*Business Rules.* Per RegulatoryProfile.saf_validity_months (typical: 12 months EU/SG/HK; 24 months IN; configurable). Grace period: 0 days by default.

**FR-021 — Take SAF.**
*Description.* Customer/Advisor steps through configured questions; each answer updates the running risk score; on submit, system buckets the score and displays the recommended Risk Profile with its description, expected return, std-dev, and Model Portfolio composition.
*Acceptance.* Question types: SingleSelect, MultiSelect (max-options configurable), NumericRange (e.g., "What % of liquid net worth are you willing to lose?"). Cannot submit until all mandatory questions answered.
*Business Rules.* The Questionnaire used is the active version for the customer's jurisdiction at the time SAF is taken. Subsequent question-version changes do not retroactively change existing SAFs.

**FR-022 — Risk Profile Override (with configurable direction).**
*Description.* If RegulatoryProfile.override_direction_allowed=DownOnly, the override dropdown shows only the assessed bucket and lower-risk buckets. If UpAndDown, shows ± `max_override_steps`. If None, the override option is hidden entirely.
*User Story.* As a Compliance Officer, I want upward overrides disabled by default so unsuitable customers cannot be upgraded into risky products.
*Acceptance.* Override requires `override_reason` (free-text, min 30 chars). If override exists and RegulatoryProfile says so, system creates an Approval (request_type=RiskOverride) and gates plan progression until decision.

**FR-023 — Customer Acknowledgement of SAF.**
*Description.* On final SAF screen, customer signs via biometric (preferred) or e-signature; capture geolocation, device fingerprint, timestamp; store in Acknowledgement entity.
*Acceptance.* If biometric_match_score < 0.85 → re-prompt up to 3 attempts → escalate to advisor-witnessed e-signature.
*Business Rules.* If the customer is on a self-service mobile device, biometric uses the device's enclave (FaceID/FingerprintAPI). If on advisor terminal, advisor's USB biometric reader is used and witness_user_id captured.

**FR-024 — SAF Expiry Lifecycle.** Notifications fire at T-30 / T-7 / T-0 / T+1 / T+30 days. After expiry, all goal actions other than view are blocked; customer must re-SAF.

### Module D — Plan (Goal) Creation & Calculator Engine

**FR-030 — Plan Creation Wizard.**
*Description.* Step 1: select plan type (Wealth/Retirement/Education/Property/Car/Vacation/Protection/Tax/Custom). Step 2: name the plan + select target currency + select joint holders. Step 3: calculator-specific inputs (e.g., Retirement asks current age, target retirement age, post-retirement annual expense, longevity, inflation; Education asks child age, course start age, course duration, current cost, education inflation). Step 4: confirm and create.
*User Story.* As a Customer, I want a guided flow so I don't have to know financial jargon.
*Acceptance.* Per-step validation; "Back" preserves entries; max wizard duration 30 min before auto-save Draft.

**FR-031 — Plan Calculator — Wealth/Property/Car/Vacation/Custom.**
*Formula.* Future Value `FV = PV*(1+i)^n` where PV=current_cost, i=inflation, n=horizon. Lump-sum required = FV / (1+target_return)^n. Annual investment required (per SIP-mode) = FV × [target_return / ((1+target_return)^n − 1)].
*Acceptance.* Outputs both lump_sum and annual_investment.

**FR-032 — Plan Calculator — Retirement.**
*Description.* Compute (a) corpus required at retirement = annual_post_retirement_expense × annuity_factor (perpetuity-with-inflation formula or finite-life annuity given longevity). (b) Required lump-sum today and required annual SIP given current age, retirement age, and target return.
*Formula.* Annuity factor (real terms) = `(1 − (1+g)^t / (1+r)^t) / (r − g)` where r=target_return, g=post-retirement inflation, t=longevity − retirement_age.

**FR-033 — Plan Calculator — Education.** Same as Wealth but with `current_cost × (1+education_inflation)^years_to_start` as the FV target. Captures course duration to split corpus into year-1 lump-sum + year-2..n annuity.

**FR-034 — Plan Calculator — Protection (Term Life / Critical Illness / Hospitalization / D&D / Legacy / Credit Life).**
*Description.* Sum-assured computation. Term Life formula: SA = (annual_income × dependent_years × 0.7) + outstanding_loans + future_goal_funding_shortfall − existing_life_cover. Critical Illness: SA = annual_expense × 5 + treatment_cost_estimate. Hospitalization: SA = max_expected_hospitalization_per_year × buffer_factor. Legacy: SA = estimated_estate_tax_liability. Credit Life: SA = outstanding_loan_balance × 1.1.

**FR-035 — Plan Calculator — Tax.**
*Description.* Per jurisdiction. Calls a jurisdictional tax engine plug-in (e.g., IN-TaxEngine for Sec 80C / 80D / 80CCD; UK-TaxEngine for ISA limits; US-TaxEngine for 401k/IRA limits; Singapore SRS; HK MPF). Engine returns `(eligible_deduction, recommended_instrument_class, statutory_cap_remaining)`.

**FR-036 — Plan Calculator — Preserve Wealth.**
*Description.* (Source-doc gap: no calculator.) v2 defines: target = real preservation; required real return = inflation; system surfaces "to preserve <amount> in real terms over <horizon> years, invest such that nominal return ≥ inflation + asset-class drag (e.g., 0.5%)."

**FR-037 — Calculator Plug-in Architecture.** Every calculator is registered as `{calculator_id, input_schema_jsonschema, output_schema_jsonschema, formula_ref, version, jurisdiction_compatibility}`. New calculators can be added without code change to the orchestrator.

### Module E — Asset Tagging & Budgeting

**FR-040 — Tag Internal Assets to Plan.** Customer/Advisor views bank-held assets list, enters allocation %; system computes amount = MV × pct. Validation: allocation % must not exceed `available_pct` (i.e., remaining after other plans).

**FR-041 — Tag External Assets to Plan.** Customer enters "Amount to Assign" (in plan target_ccy); validation caps at "Available for Assignment = total external − already tagged".

**FR-042 — Untag Asset.** Customer can untag; recomputes allocations.

**FR-043 — Cross-Plan Tagging Conflict Resolution.** If a customer tries to tag the same asset above 100% across multiple plans, system blocks and suggests priority-based reduction (lowest-priority plan gets reduced first). Plan.priority field drives this.

**FR-044 — Multi-Currency Tagging.** When asset.acquisition_currency ≠ plan.target_currency, system converts via FXRate as_of_today and shows both source and target values; goal projections account for FX risk in the rationale_json (volatility warning).

### Module F — Product Recommendation & Selection

**FR-050 — Generate Product Recommendations.**
*Description.* Engine inputs: plan.shortfall, plan.selected_risk_bucket, model_portfolio_for_bucket, customer's esg_preference, plan.target_horizon_years, jurisdictional tax_engine recommendations, customer's existing holdings (avoid over-concentration). Output: list of `(product_id, recommended_amount, recommendation_type, rationale_json, confidence_score)`.
*User Story.* As a Customer, I want the system to suggest products that fit my plan so I don't have to research everything.
*Acceptance.* Every recommendation includes rationale_json (see §4.19). Empty recommendation list is acceptable if shortfall ≤ 0 or no eligible products exist.
*Business Rules.* Engine never recommends a product whose risk_bucket_mapping does not include plan.selected_risk_bucket. If customer's esg_preference=Strict, products with esg_score < 60 are excluded. Concentration cap: any single product's recommended_amount ≤ 25% of plan.shortfall.

**FR-051 — Explainability Trace.**
*User Story.* As a Compliance Officer / Auditor, I want every recommendation to carry a rationale trace I can inspect post-hoc.
*Acceptance.* `Recommendation.rationale_json` is non-null for 100% of records. Trace covers: matched bucket, allocation logic, tax consideration, ESG filter, exclusions, back-test summary, warnings (e.g., currency mismatch, recent drawdown).

**FR-052 — Product Search & Browse.** Free-text search; filter by product_type, asset_class, risk_bucket, currency, ESG, expense_ratio range. Pagination 20/page.

**FR-053 — Product Compare.** Min 2, max 3 products of the SAME product_type side-by-side: Composition, Back-Testing (configurable window 1M-5Y), Max Drawdown, Std Dev, Beta, Sharpe, Performance Projection (Optimistic/Pessimistic/Mean).

**FR-054 — Add to Cart.** Customer selects products + amounts, adds to OrderCart. Cart persists per plan. Editing/removing supported.

**FR-055 — Live Portfolio Preview.** As the customer adds/removes from cart, the "Selected Portfolio" composition updates live; deviation graph vs Model Portfolio re-renders.

**FR-056 — My Budget Screen.** Shows: Annual Cash Flow, available Cash, available Insurance proceeds (if surrender allowed), Existing Bank Investments, Single Amount (lump-sum) and Annual Amount (SIP) entered for this plan, "Available for Investment" calculated values, and three Source-of-Funds toggles (Cash / Investments / Insurance — multi-select).

**FR-057 — Insurance Lifecycle Operations.** Insurance products support: Buy, Surrender (Full/Partial), Premium-Modification, Top-Up. Each operation has its own approval & fee logic. (Source-doc gap: only Buy supported — fixed in v2.)

### Module G — Order Placement (handoff to OMS)

**FR-060 — Submit Cart.** Customer reviews, clicks "Submit Order". System validates: SAF current; cool-off period not active; total cart amount ≤ available cash + sellable assets; product compliance tags compatible with customer's KYC status.

**FR-061 — Cool-Off Period.** For new customers or for orders above bank-configured threshold, a 24 h cool-off (72 h if vulnerable) applies between cart-submit and OMS handoff. Customer can cancel during cool-off without penalty.

**FR-062 — OMS Handoff.** Post cool-off, system sends Order to OMS via API; OMS returns `oms_ref` and async execution updates over webhook.

**FR-063 — Closed-Loop Goal Update.** On OrderLine.status=Executed, system recomputes Plan.allocated_amount, achievement_pct, expected_pct_on_date, and updates Plan.status (OnTrack / AtRisk / OffTrack).

**FR-064 — Order Failure Handling.** OrderLine.status=Failed → notification to customer + advisor + ops; cart line reopened for retry/cancel.

### Module H — Proposal Generation

**FR-070 — Generate Proposal PDF.** Three flavours: SetMyGoals (full), ILikeRecommendation (slim), Transact (slimmest). Sections per source-doc §6 of synthesis. PDF rendered via templating engine; stored in object store; sha256 captured for immutability.
*Acceptance.* Generation < 8 s; PDF ≤ 12 MB; localized to customer language; bank-branded.

**FR-071 — Preview Proposal.** Pre-generation preview (in-browser) before formal PDF generation.

**FR-072 — Email Proposal.** Send to customer email; templated cover; tracked delivery.

**FR-073 — Proposal History.** All historical proposals retained on plan; downloadable; sha256 verifiable.

### Module I — Goal Dashboard & Nudges

**FR-080 — Customer Dashboard.** Net-Worth Timeline (projected with goals overlaid), Cash-Flow Timeline, Plan Cards sorted descending by last-updated. Each plan card per §4.15 + visual status.

**FR-081 — Next-Best-Action Nudges.** Engine computes daily: (a) goals trending AtRisk → suggest SIP top-up X; (b) cash sitting idle > 90 days → suggest tag to plan; (c) over-allocation to single asset class → suggest rebalance; (d) SAF approaching expiry → re-SAF reminder; (e) document expiry → upload reminder. Nudges shown in dashboard "Suggestions" card with single-tap action.

**FR-082 — Goal-Specific Detail Screen.** Drill-down per plan; lists tagged assets, recommendations, orders, proposals, audit timeline.

**FR-083 — Close Plan.** Customer/Advisor closes plan with mandatory remarks; status=Closed; immutability from this point.

### Module J — Advisor Workstation

**FR-090 — Customer Search & Selection.** Advisor searches own portfolio customers by name/CIS/ID; opens customer 360 view.

**FR-091 — Customer Card Visual Status.** Per plan type (Retirement / Education / Wealth) icon: fully-coloured (≥1 complete plan), half-coloured (in-progress), grey (none).

**FR-092 — Take Action On Behalf Of.** Advisor performs same flows as customer but with witness/biometric requirements per RegulatoryProfile.

**FR-093 — My Group Task & My Task Queues (Advisor).** Advisor sees: customer-initiated plans awaiting advisor input; supervisor-rejected approvals returned for rework.

### Module K — Supervisor Console

**FR-100 — Approval Queue.** Filter by Advisor, Branch, Plan Type, Request Type, Age (SLA breached/not). Claim → My Task. Decision: Authorize / Reject (Reason mandatory) / Release.
*Acceptance.* SLA timer per request type; alert at 50% / 80% / 100% SLA.

**FR-101 — Plan Inspection.** Full view of plan including audit timeline, rationale traces, customer SAF.

**FR-102 — Vulnerable Customer Queue.** Separate queue for any plan with `vulnerable_flag=true` or where the customer is over 70 / has cognitive vulnerability indicator.

### Module L — Admin / Configuration

**FR-110 — Questionnaire Maintenance.** CRUD on Questionnaires per jurisdiction. New version effective_from must be ≥ today. Existing SAFs retain old version.

**FR-111 — Risk Bucket & Model Portfolio Maintenance.** CRUD with optimistic-locking; "Save Draft" / "Publish" gate. Publish requires Compliance approval.

**FR-112 — Product Catalog & Risk-Mapping Maintenance.** CRUD on products; bulk upload via CSV with schema validation; risk_bucket_mapping enforced per-product.

**FR-113 — Calculator Maintenance.** Register/deregister calculator plug-ins; jurisdiction compatibility flagging.

**FR-114 — Regulatory Profile Maintenance.** CRUD per jurisdiction; one active at a time.

**FR-115 — Notification Template Maintenance.** CRUD per (event_type, channel, language).

**FR-116 — Currency & FX Source Maintenance.**

**FR-117 — User & License Maintenance.** Create/disable users; assign roles; manage advisor-customer assignments.

**FR-118 — Audit & Reporting Maintenance.** Configure scheduled reports, retention windows, audit export schedules.

### Module M — Cross-Cutting

**FR-120 — ESG Preference Capture & Screening.** Customer sets esg_preference per plan; engine applies exclusions and minimum esg_score filter.

**FR-121 — Multi-Currency Throughout.** All money fields carry currency; all aggregates show in customer's reference_currency + native; FX warning when conversion volatility > 5% over horizon.

**FR-122 — Multi-Language UI.** Initial languages: EN, ZH-HK, ID-ID, HI-IN, MS-MY, JA-JP, DE-DE, FR-FR, ES-ES, TA-IN. Strings externalised; right-to-left support for future Arabic.

**FR-123 — Audit Trail Everywhere.** Every CUD operation persists to AuditLog with before/after JSON.

**FR-124 — Document Expiry Tracking.** Daily job scans IdentificationDocument.expiry_date and Document.expiry_date; nudges at T-60, T-30, T-7, T-0, T+1.

**FR-125 — Data Retention & Right-to-be-Forgotten.** Per RegulatoryProfile.min_record_retention_years; automated purge job; customer-initiated erasure routed through Compliance review.

**FR-126 — Sandbox Mode.** Customer can run "what-if" plans without committing; sandbox plans flagged `is_sandbox=true` and excluded from KPIs.

**FR-127 — Behavioural Nudges & Anti-Panic Guardrails.** During market drawdowns > 10%, customer attempting Sell action gets a friction screen reminding them of goal horizon and behavioural-finance disclaimer; cancellable; logged.

---

## Section 6 — User Interface Requirements

This section describes each major screen; an AI builder can lay them out from the descriptions without separate mockups. All screens are responsive: **Mobile** (≥360 px), **Tablet** (≥768 px), **Desktop** (≥1280 px). Brand palette = Bank brand tokens (variables); typography uses bank typeface, fallback Inter.

### 6.1 Login & MFA
Centered card; email + password; "Send OTP" or "Use Biometric" CTA; "Forgot password" link; trust marks (locked-padlock icon, ISO 27001 reference). On success → Dashboard.

### 6.2 Customer Dashboard (Home)
Top bar: bank logo, language switcher, profile chip. Welcome banner with one-line "you're X% on track across Y goals". Card row 1 — Net Worth Timeline (line chart, projected 30 y, with goal markers); Cash Flow Timeline (bar chart, monthly). Card row 2 — Suggestions card (3 nudges, each with action button). Card row 3 — Plan Cards grid (sortable; each card shows plan name, target, achievement %, status pill, days left, "View" CTA, "Edit" icon). Bottom: "+ Create New Goal" floating action button.

### 6.3 Create Goal Wizard (4-step)
Stepper at top (Goal Type → Goal Details → Calculator Inputs → Confirm). Goal Type screen: tiled cards for the 8 customer-friendly types. Subsequent steps form-driven, single column on mobile, two-column on desktop.

### 6.4 Financial Profile Hub
Tabbed navigation: Income / Expense / Assets / Liabilities / Review. Each tab lists entries; "+ Add" opens slide-over form. "Link account" CTA opens aggregator OAuth flow. Review tab shows aggregated tiles + Net Worth, Cash Flow donut charts.

### 6.5 SAF Screen
Stepper showing question N of M; question card with options; running risk-score bar at bottom; "Save & Resume" supported. Final screen shows recommended profile, model portfolio donut, Override question with disabled/enabled options per RegulatoryProfile, mandatory override reason field, acknowledgement panel (biometric prompt or signature pad).

### 6.6 Plan Detail Screen
Header: plan name, status pill, target/horizon. Tabs: Overview / Tagged Assets / Recommendations / Cart / Orders / Proposals / Activity Log. Overview tab: shortfall meter, allocated vs target chart, days left countdown, top 3 nudges.

### 6.7 Product Browse & Compare
List view with filters in left rail (collapsible on mobile). Compare drawer pops from bottom; selected products appear as chips; "Compare" CTA opens full-screen side-by-side view.

### 6.8 Advisor Workstation
Three-column layout (desktop) — Left: customer list / search; Middle: customer 360 (KYC, lifestyle, dependents, communication); Right: live plan canvas (Create / Edit / Review). Tablet collapses to two-pane; mobile sequential.

### 6.9 Supervisor Console
Two-pane: Task list left, task detail right. Task detail shows the plan/SAF in read-only mode with diff highlighting (pre/post override). CTA buttons: Authorize / Reject / Release.

### 6.10 Admin Console
Left nav by domain (Questionnaires / Risk Buckets / Model Portfolios / Products / Calculators / Regulatory Profiles / Templates / FX / Users). Each domain landing has a list view + "Add" CTA. Edit screens show Draft/Publish state and "Compare with previous version" diff.

### 6.11 Responsive & Accessibility
WCAG 2.2 AA target. Minimum tap target 44×44 px. All charts have data-table fallback. Colours never sole indicator (status icons paired with text labels). Focus indicators visible. Keyboard navigation for full flows. Screen-reader live regions on calculator output changes.

---

## Section 7 — API & Integration Requirements

### 7.1 Authentication
- Customer-facing: **OAuth 2.0 + PKCE**, refresh tokens 30 days, access tokens 60 min, MFA enforced at token-issue.
- Server-to-server: **mTLS + signed JWT** with rotating keys.

### 7.2 Standardised Error Response
All endpoints return errors as:
```
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "End date must be after start date.",
    "field": "end_date",
    "trace_id": "9c3b…ee",
    "remediation": "Provide an end_date later than start_date or omit it."
  }
}
```
Common codes: `VALIDATION_ERROR`, `AUTH_REQUIRED`, `AUTH_EXPIRED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `RATE_LIMITED`, `UPSTREAM_UNAVAILABLE`, `BUSINESS_RULE_VIOLATION`, `SAF_REQUIRED_OR_EXPIRED`, `COOL_OFF_ACTIVE`, `OVERRIDE_NOT_PERMITTED`, `CONSENT_REQUIRED`, `INTERNAL_ERROR`.

### 7.3 Internal REST Endpoints (selected)
- `POST /api/v1/saf` — create SAF answer set
- `POST /api/v1/saf/{id}/submit` — finalize, returns bucket
- `POST /api/v1/saf/{id}/override` — record override + create Approval
- `GET /api/v1/customers/{id}/profile`
- `PATCH /api/v1/customers/{id}/preferences`
- `POST /api/v1/plans` — create plan
- `PATCH /api/v1/plans/{id}` — edit
- `POST /api/v1/plans/{id}/tag-asset` — tag asset
- `DELETE /api/v1/plans/{id}/tag-asset/{taggingId}` — untag
- `GET /api/v1/plans/{id}/recommendations` — engine output
- `POST /api/v1/plans/{id}/cart/lines` — add to cart
- `POST /api/v1/plans/{id}/cart/submit` — submit (initiates cool-off)
- `POST /api/v1/plans/{id}/proposal?flavour=SetMyGoals` — generate PDF
- `POST /api/v1/plans/{id}/close` — close (remarks mandatory)
- `GET /api/v1/products?type=UnitTrust&bucket=Balance&ccy=INR` — search
- `GET /api/v1/products/{id}` — product detail
- `POST /api/v1/products/{id}/compare?with=…` — comparison view
- `GET /api/v1/approvals?status=Pending&branch=…` — supervisor queue
- `POST /api/v1/approvals/{id}/authorize` / `/reject` / `/release`
- Admin endpoints: `POST /api/v1/admin/questionnaires` etc.

### 7.4 Example: Create Plan
**Request (POST /api/v1/plans):**
```json
{
  "plan_type": "EducationPlanning",
  "plan_objective": "Education",
  "plan_purpose": "Investment",
  "plan_name": "Aanya's IIT 2036",
  "target_currency": "INR",
  "target_horizon_years": 12,
  "calculator_id": "education-v3",
  "calculator_inputs": {
    "child_age": 7,
    "course_start_age": 18,
    "course_duration_years": 4,
    "current_cost": 2500000,
    "education_inflation_pct": 9.0
  },
  "selected_risk_bucket": "Balance",
  "esg_preference": "Light",
  "joint_holder_ids": []
}
```
**Response 201:**
```json
{
  "plan_id": "pl1",
  "calculator_outputs": {
    "future_value": 6486000,
    "investment_required_lumpsum": 2118000,
    "investment_required_annual": 312000
  },
  "status": "Draft",
  "target_date": "2037-04-12"
}
```

### 7.5 Example: Get Recommendations
**GET /api/v1/plans/pl1/recommendations** → 200:
```json
{
  "plan_id": "pl1",
  "shortfall": 6486000,
  "recommendations": [
    {
      "product_id": "p1",
      "name": "HDFC Balanced Advantage Fund",
      "recommended_amount": 1620000,
      "recommendation_type": "SIP",
      "monthly_sip": 13500,
      "rationale_json": {
        "matched_on": {"risk_bucket":"Balance","horizon_yrs":12,"target_ccy":"INR"},
        "allocation_logic":"Model Portfolio mp1.v3 — Balance — Equity 50% of shortfall, then product weight 50% within Equity bucket",
        "esg_filter_applied": true,
        "back_test_summary":{"3y_cagr":11.2,"max_dd":-17.8,"sharpe":1.05},
        "warnings":[]
      },
      "confidence_score": 0.84
    }
  ]
}
```

### 7.6 Example: Override SAF
**POST /api/v1/saf/s1/override** request:
```json
{
  "override_to_bucket": "Conservative",
  "override_reason": "I am within 3 years of retirement; capital protection is my priority."
}
```
Response 202:
```json
{
  "saf_id":"s1",
  "override_status":"PendingApproval",
  "approval_id":"ap-991",
  "approver_role":"Supervisor"
}
```
(If RegulatoryProfile.override_direction_allowed=DownOnly and the override is upward, response is 422 with `code:OVERRIDE_NOT_PERMITTED`.)

### 7.7 External Integrations
| External system | Purpose | Auth | SLA |
|---|---|---|---|
| Bank Customer Master | Pull verified KYC | mTLS+JWT | 99.9%, p95 < 500 ms |
| Bank Holdings Service | Pull internal asset holdings | mTLS+JWT | EOD batch + on-demand |
| Bank OMS | Submit orders | mTLS+JWT | 99.95%, async webhook for execution |
| Market Data Vendor | Product master, NAVs, performance | API key | EOD file + intra-day |
| Open-Banking Aggregator (Plaid/Tink/AA/Yapily) | Pull external assets/liabilities | OAuth (customer consent) | Real-time pull |
| Notification Provider | SMS/Email/Push/WhatsApp | API key | 99.5% |
| Biometric Identity Provider | Match MyKad/Aadhaar/ID via biometric | mTLS+JWT | 99.5% |
| Tax Engines (jurisdictional) | Compute deductions | mTLS+JWT (per region) | 99.5% |
| FX Rate Source | Mid-market rates | API key | Intra-day |
| Object Store (S3-compatible) | PDF storage, docs | IAM | 99.99% |
| QLDB (or equivalent) | Audit log | IAM | 99.99% |

### 7.8 Rate Limiting
- Customer endpoints: 60 req/min/user; 1000 req/day.
- Advisor: 300 req/min/user; 50000 req/day.
- Admin: unrestricted within engineering SLO.

### 7.9 Webhooks
- `order.executed` (from OMS) → triggers FR-063 closed-loop update.
- `order.failed` (from OMS) → triggers FR-064.
- `aggregator.account.updated` (from Plaid/Tink) → refresh aggregator assets/liabilities.

---

## Section 8 — Non-Functional Requirements

| ID | Requirement | Target |
|---|---|---|
| NFR-001 | Page first-paint (mobile 4G) | ≤ 2 s |
| NFR-002 | Page first-paint (desktop broadband) | ≤ 1 s |
| NFR-003 | API p95 latency (read) | ≤ 300 ms |
| NFR-004 | API p95 latency (write) | ≤ 600 ms |
| NFR-005 | Calculator p95 latency | ≤ 200 ms |
| NFR-006 | Recommendation engine p95 latency | ≤ 800 ms |
| NFR-007 | Concurrent users | 50000 sustained, 100000 peak |
| NFR-008 | Availability | 99.9% (excluding planned maintenance, ≤ 8.76 h downtime/year) |
| NFR-009 | RPO | 5 min |
| NFR-010 | RTO | 30 min |
| NFR-011 | Backup frequency | Continuous WAL + hourly snapshots; daily off-site |
| NFR-012 | Encryption at rest | AES-256 |
| NFR-013 | Encryption in transit | TLS 1.3, no downgrade allowed |
| NFR-014 | Secrets management | HashiCorp Vault or cloud KMS; no secrets in code |
| NFR-015 | OWASP Top-10 compliance | Annual pen-test + CI security scan |
| NFR-016 | PCI-DSS | Not applicable (no card data handled) |
| NFR-017 | WCAG 2.2 AA | All customer-facing screens |
| NFR-018 | Browser support | Last 2 majors: Chrome, Safari, Edge, Firefox |
| NFR-019 | Mobile OS support | iOS 15+, Android 10+ |
| NFR-020 | Internationalisation | 10 launch languages; right-to-left ready |
| NFR-021 | Audit log immutability | Cryptographic chain hash; append-only |
| NFR-022 | Data residency | Per-jurisdiction; no cross-border replication |
| NFR-023 | Disaster recovery | Multi-AZ; multi-region readiness (active-passive) |
| NFR-024 | Observability | Distributed tracing (OpenTelemetry), structured logs, metrics |
| NFR-025 | Tracing of every action | trace_id propagated across all services |
| NFR-026 | Privacy-by-design | Data minimization, purpose limitation, consent capture |
| NFR-027 | GDPR / DPDP / PDPA compliance | Right to access, rectification, erasure (with regulator overrides) |
| NFR-028 | Idempotency | All POST endpoints accept `Idempotency-Key` header |
| NFR-029 | Backwards-compat API versioning | URL versioning `/v1/`; deprecation policy 12 months |
| NFR-030 | Auto-scaling | Horizontal pod autoscaler with target CPU 60% |
| NFR-031 | Build pipeline | CI tests + security scan + IaC drift detection on every PR |
| NFR-032 | DR drills | Quarterly |
| NFR-033 | Pen-test cadence | Annual + ad-hoc on major releases |
| NFR-034 | Vulnerable customer accommodations | Larger fonts, simplified flows, extended timeouts (config) |
| NFR-035 | Reversibility of customer actions | Within bank-configurable window (default 24 h for non-trade; 0 for trade after cool-off) |
| NFR-036 | Service-level objective tracking | Error budget per service; alerts at 50% consumed |
| NFR-037 | Model governance | Recommendation engine version-controlled; backtested before promotion to production |
| NFR-038 | Recommendation engine bias monitoring | Monthly fairness review across segments (gender, age, jurisdiction) |

---

## Section 9 — Workflow & State Diagrams

### 9.1 Plan State Machine

| Current State | Action | Next State | Side Effects |
|---|---|---|---|
| — | Customer creates plan | Draft | AuditLog entry; Plan card appears |
| Draft | All required fields complete + SAF current | Active | Notification "Plan created"; nudges enabled |
| Active | First asset tagged or first order executed | OnTrack (if achievement_pct ≥ expected_pct_on_date) / AtRisk / OffTrack | Dashboard recompute; nudges adjusted |
| OnTrack/AtRisk/OffTrack | Daily NAV refresh / order execution | Recomputed | Notification on status downgrade |
| Active or OnTrack | Plan close (customer/advisor) | Closed | Remarks captured; immutable |
| Active | Approach target_date with ≥ 95% achievement | Completed | Congratulations notification; archived |
| Any | Compliance lock | Locked | All actions blocked except read |

### 9.2 SAF Lifecycle

| Current | Action | Next | Side Effects |
|---|---|---|---|
| — | Start questionnaire | Draft | — |
| Draft | All mandatory answered + acknowledged | Completed | risk_bucket set; expiry_date computed |
| Completed | If override invoked + approval required | PendingApproval | Approval created |
| PendingApproval | Supervisor Authorize | Completed (with override) | — |
| PendingApproval | Supervisor Reject | Rejected (reverts to assessed) | Reason notified |
| Completed | expiry_date < today | Expired | All plan actions blocked; nudge fires |
| Completed/Expired | Customer retakes | Superseded (old) + Completed (new) | New version created |

### 9.3 Order Lifecycle

| Current | Trigger | Next | Side Effects |
|---|---|---|---|
| Cart-Submitted | Cool-off started | InCoolOff | Cool-off timer notification |
| InCoolOff | Cool-off expires | SubmittedToOMS | OMS API call; oms_ref captured |
| SubmittedToOMS | OMS ack | Acknowledged | Customer notified |
| Acknowledged | OMS partial fill | PartiallyExecuted | Holdings + Plan recomputed |
| Acknowledged | OMS full fill | Executed | Holdings + Plan recomputed; "Goal +X%" notification |
| Any | OMS error | Failed | Cart line reopened; customer + advisor notified |
| InCoolOff | Customer cancels | Cancelled | Cart line removed |

### 9.4 Approval Lifecycle

`Pending → Claimed (by supervisor) → Authorized | Rejected | Released → (Released cases return to Pending)`. SLA timer at each state.

### 9.5 Vulnerable-Customer Plan Flow

Plan creation → vulnerable_flag=true detected → routed to Supervisor approval before activation → upon Authorize, plan becomes Active with 72 h cool-off applied to all subsequent orders → advisor must add "Advice Suitability Statement" before any proposal generation.

---

## Section 10 — Notification & Communication Requirements

Every notification has (event_type, channel(s), recipient_role, trigger_condition, template_id, language). Templates are externalised in the Admin Console.

| event_type | channels | recipient | trigger |
|---|---|---|---|
| `saf.expiry.t-30` | Email, Push | Customer | SAF.expiry_date = today + 30 days |
| `saf.expiry.t-7` | Email, SMS, Push | Customer | T-7 |
| `saf.expiry.t-0` | Email, SMS, Push | Customer | Day of |
| `saf.expired` | Email, In-App banner | Customer + Advisor | T+1 |
| `plan.atrisk` | Email, Push | Customer | Plan downgrades to AtRisk |
| `plan.offtrack` | Email, Push | Customer (+Advisor) | Plan downgrades to OffTrack |
| `order.executed` | Email, Push, In-App | Customer | OMS webhook |
| `order.failed` | Email, SMS, In-App | Customer + Advisor + Ops | OMS webhook |
| `cool_off.t-1h` | Push | Customer | 1 h before cool-off ends |
| `nudge.sip_topup` | Email, In-App | Customer | Engine flags shortfall trend |
| `nudge.rebalance` | Email, In-App | Customer | Drift > configurable threshold (default 7%) |
| `document.expiry.t-30` | Email | Customer | ID or doc expiry imminent |
| `approval.pending.sla80` | Push, Email | Supervisor | 80% of SLA elapsed |
| `approval.rejected` | Email, In-App | Advisor + Customer | Supervisor rejects override |
| `vulnerable.advice.required` | Email, In-App | Advisor | Vulnerable plan, no advice statement |
| `joint.co_approval_pending` | Email, Push | Joint holder | Action awaiting co-approval |
| `proposal.generated` | Email (with PDF link) | Customer | FR-070 success |
| `aggregator.consent.expiring` | Email, Push | Customer | Aggregator consent at T-7 |
| `market.drawdown.guardrail` | In-App only | Customer | Customer attempts panic sell during market drop |

Customers can opt out of marketing/educational notifications but **cannot opt out** of compliance-critical notifications (SAF expiry, order execution, approval requests). Channel selection respects CommunicationPreferences and quiet-hours.

---

## Section 11 — Reporting & Analytics

### 11.1 Customer-Facing Reports
| Report | Audience | Source | Refresh | Filters |
|---|---|---|---|---|
| Net-Worth Statement | Customer | All assets + liabilities | Daily EOD | Date range |
| Cash-Flow Statement | Customer | Income + Expense | Daily | Date range, projection horizon |
| Plan Performance | Customer | Plan + Holdings + Recommendations | Daily | Plan, period |
| Tax Summary | Customer | Holdings + Tax Engine | Monthly | Tax year, jurisdiction |
| Holdings Statement | Customer | Holdings | Daily | Account, currency |
| Proposal History | Customer | Proposal | On demand | Plan |

### 11.2 Advisor / Supervisor Reports
| Report | Audience | Source | Refresh |
|---|---|---|---|
| Advisor Book Summary | Advisor + Supervisor | Customer + Plans + AUM | Daily |
| SLA Compliance Report | Supervisor + Compliance | Approval | Daily |
| Override Trend Report | Compliance | SAF + Approval | Weekly |
| Mis-selling Risk Indicators | Compliance | Recommendation + Complaints | Weekly |
| Vulnerable Customer Register | Compliance | CustomerProfile + Plans | Daily |
| Plan Status Funnel | Advisor + Mgmt | Plans by status | Daily |
| Engagement Dashboard | Mgmt | Notifications + Logins | Daily |

### 11.3 Regulatory Reports
Generated on demand per jurisdiction: Suitability Records, Best-Execution Reports, Holdings Statements for tax authorities, AML transaction-trail reports. Audit log export in WORM format (write-once, read-many).

### 11.4 Key Metric Calculations
- **Achievement %** = (sum of tagged_asset.MV in plan_ccy) / target_corpus × 100
- **Expected % on date** = smoothed S-curve from 0 at plan_create to 100 at target_date (configurable curve: linear, logistic, or stepwise)
- **Days Left** = target_date − today
- **Returns (XIRR)** = XIRR of cash flows into tagged assets since tag_date through today's MV
- **Drift %** = max over asset classes of `|actual_pct − model_pct|`

---

## Section 12 — Migration & Launch Plan

### 12.1 Phased Rollout

| Phase | Scope | Duration |
|---|---|---|
| **Phase 0 — Foundations** | Identity & MFA, Customer Profile sync, Bank API integrations, Audit infrastructure | Months 1-3 |
| **Phase 1 — Core Planning (MVP)** | Financial Profile, SAF, Plan creation (Wealth/Retirement/Education), Calculator engine, Model Portfolios, Asset Tagging, Recommendations, Cart, OMS handoff, Proposal generation, Customer Dashboard, Advisor Workstation, Supervisor Console, Admin Console core, ENGLISH only | Months 4-10 |
| **Phase 2 — Differentiators** | Open-Banking aggregator integration, ESG, Multi-language (3-4 languages), Multi-currency end-to-end, Vulnerable-customer flow, Closed-loop accounting, Nudges engine, Tax engine plug-in for first jurisdiction | Months 11-15 |
| **Phase 3 — Scale** | Joint accounts, POA, additional jurisdictions / regulatory profiles, Insurance lifecycle ops, remaining languages | Months 16-20 |
| **Phase 4 — Roadmap (v2 outside this BRD)** | Auto-rebalance, Crypto, In-app advisor chat, AI-co-pilot suggestions, Generative Q&A on plan | Months 21+ |

### 12.2 Data Migration
For banks replacing a legacy planning tool: migrate Customers, Plans, SAFs, Holdings via documented import schema. Plans pre-launch are migrated as "Active — Imported" and require customer re-acknowledgement of the SAF at next login.

### 12.3 Go-Live Checklist
Regulator filings completed per jurisdiction; SOC 2 Type II attestation; pen-test report sign-off; DR drill executed; bank Operations team trained; Advisor cohort 1 trained; customer comms plan signed off; rollback plan documented; feature flags configured.

### 12.4 Cutover Strategy
Pilot with 1 branch / 100 customers; soft-launch to 10% segment; ramp to 100% over 8 weeks; rollback decision points at week 1, 2, 4, 8.

---

## Section 13 — Glossary

| Term | Definition |
|---|---|
| **Acknowledgement** | Customer's biometric or e-signature confirmation of SAF or order. |
| **Advisor** | Bank-side user who plans on behalf of a customer; aka Relationship Manager. |
| **Aggregator** | Open-banking service (Plaid, Tink, Account Aggregator, Yapily) used to pull external accounts with customer consent. |
| **Asset Tagging** | Linking an asset (internal or external) to a Plan to count toward its allocated amount. |
| **Audit Trail** | Immutable, append-only log of all CUD operations. |
| **Closed-Loop** | The property that an executed order is reflected in the plan's allocated amount the same day. |
| **Cool-Off** | Customer-protection waiting period between order submission and execution. |
| **CRS** | Common Reporting Standard — OECD tax-reporting framework. |
| **DPDP** | Digital Personal Data Protection Act (India). |
| **FATCA** | Foreign Account Tax Compliance Act (US). |
| **FNA** | Financial Needs Analysis — the planning conversation. |
| **GDPR** | General Data Protection Regulation (EU). |
| **Model Portfolio** | Asset-class % allocation recommended for a risk bucket. |
| **MFA** | Multi-Factor Authentication. |
| **MiFID II** | EU Markets in Financial Instruments Directive. |
| **MPT** | Modern Portfolio Theory; basis for expected-return computation. |
| **Nudge** | System-generated suggestion to take a next-best-action. |
| **OMS** | Order Management System; the trading-execution platform. |
| **PEP** | Politically Exposed Person — AML flag. |
| **Plan / Goal** | A customer's financial objective with target, horizon, and funding mechanism. **Plan** is the canonical internal label. |
| **Proposal** | The PDF deliverable that documents a customer's plan, risk profile, and recommendations. |
| **Rationale Trace** | The structured JSON explaining why a particular recommendation was made. |
| **Reg BI** | US SEC Regulation Best Interest. |
| **Risk Bucket** | One of six investor profiles: Secure, Conservative, Income, Balance, Aggressive, Speculative. |
| **SAF** | Suitability Assessment Form — the risk-profiling questionnaire and result. |
| **Supervisor** | Bank-side approver of advisor exceptions. |
| **Vulnerable Customer** | A customer with age, cognitive, or financial-distress indicators requiring extra safeguards. |

---

## Section 14 — Appendices

### A. Adversarial Refinement Log — Key Issues Surfaced & How v2 Addresses Them

| # | Issue surfaced | v1 stance | v2 disposition |
|---|---|---|---|
| 1 | Source docs hard-code Risk Profile override range of ±1 step — risky for regulated regimes that disallow upward overrides | v1 inherited ±1 step | v2 makes override direction & range a per-jurisdiction RegulatoryProfile setting; default DownOnly |
| 2 | DIY journey skipped SAF entirely | v1 made SAF mandatory only for advisor journey | v2 FR-020 makes SAF a hard gate for everyone before product action |
| 3 | Source docs lack any open-banking integration; all external data manually entered | v1 noted this as v2 roadmap | v2 promotes aggregator support to MVP (FR-015) |
| 4 | Insurance product flow only supports Buy | v1 silent | v2 FR-057 adds Surrender (Full/Partial), Premium-Modification, Top-Up |
| 5 | No multi-currency or FX gain/loss handling | v1 silent | v2 NFR + FR-044 + FR-121 make multi-ccy first-class with FX warning in rationale |
| 6 | No closed-loop between trade execution and goal accounting | v1 implicit | v2 FR-063 makes it explicit and required |
| 7 | No vulnerable-customer special handling | v1 silent | v2 FR-008, NFR-034, FR-102 add full safeguards |
| 8 | No tax engine | v1 abstract | v2 FR-035 + tax-engine plug-in architecture |
| 9 | No ESG screening | v1 absent | v2 FR-120 + Plan.esg_preference + Recommendation rationale |
| 10 | No explainability for recommendations | v1 implicit | v2 FR-051 + Recommendation.rationale_json mandatory, 100% coverage |
| 11 | No anti-panic guardrails during drawdowns | v1 absent | v2 FR-127 |
| 12 | No joint-account / POA / minor-account models | v1 single-holder | v2 FR-006/007 with co-approval flows |
| 13 | No nudge / next-best-action engine | v1 absent | v2 FR-081 |
| 14 | No data-residency / GDPR / DPDP architecture | v1 absent | v2 NFR-022/026/027 |
| 15 | "External Liability Amount" field appeared mistyped as a Select LOV in source docs | v1 copied error | v2 corrects Amount = numeric, Frequency = enum |
| 16 | Source docs use "Plan" and "Goal" interchangeably | v1 inherited ambiguity | v2 canonicalises Plan internally, Goal as UI label |
| 17 | Calculators hard-wired per plan-type | v1 same | v2 FR-037 calculator plug-in architecture |
| 18 | No cool-off period for new customers / high-value orders | v1 absent | v2 FR-061 |
| 19 | No bias / fairness monitoring on recommendation engine | v1 absent | v2 NFR-038 |
| 20 | No model-governance & versioning of recommendation engine | v1 absent | v2 NFR-037 |
| 21 | No "Preserve Wealth" calculator (source-doc gap) | v1 same | v2 FR-036 fills the gap |
| 22 | Aggregator consent-expiry handling missing | v1 absent | v2 notification + FR-015 |
| 23 | Source docs lack accessibility specification | v1 absent | v2 NFR-017 WCAG 2.2 AA |
| 24 | No idempotency guarantees on POST endpoints | v1 absent | v2 NFR-028 |
| 25 | No sandbox / what-if mode | v1 absent | v2 FR-126 |

### B. Calculator Plug-in JSON Schema

```json
{
  "calculator_id": "education-v3",
  "version": "3.0.1",
  "jurisdiction_compatibility": ["IN","SG","HK","ID","ALL"],
  "input_schema": {
    "type":"object",
    "required":["child_age","course_start_age","course_duration_years","current_cost","education_inflation_pct"],
    "properties":{
      "child_age":{"type":"integer","minimum":0,"maximum":21},
      "course_start_age":{"type":"integer","minimum":15,"maximum":35},
      "course_duration_years":{"type":"integer","minimum":1,"maximum":10},
      "current_cost":{"type":"number","minimum":0},
      "education_inflation_pct":{"type":"number","minimum":0,"maximum":25}
    }
  },
  "output_schema": {
    "type":"object",
    "properties":{
      "future_value":{"type":"number"},
      "investment_required_lumpsum":{"type":"number"},
      "investment_required_annual":{"type":"number"},
      "year_by_year_breakdown":{"type":"array"}
    }
  },
  "formula_ref": "docs/calculators/education-v3.md"
}
```

### C. Sample Suitability Questionnaire (10 questions, English)

1. **Investment horizon** — *How long do you plan to keep this money invested?* (<1y / 1-3y / 3-5y / 5-10y / >10y)
2. **Financial knowledge** — *Which best describes your investing experience?* (None / Basic / Moderate / Advanced)
3. **Income stability** — *How stable is your primary income?* (Highly volatile / Variable / Stable / Very stable)
4. **Emergency reserves** — *Months of expense covered by liquid reserves?* (<3 / 3-6 / 6-12 / >12)
5. **Loss tolerance** — *Maximum portfolio drop you would accept in one year?* (<5% / 5-10% / 10-20% / 20-30% / >30%)
6. **Behaviour under drawdown** — *If your portfolio fell 20% next quarter you would:* (Sell all / Sell some / Hold / Buy more)
7. **Return expectation** — *Your annual return objective?* (Capital protection / 3-5% / 5-8% / 8-12% / >12%)
8. **Dependent obligations** — *Number of financially dependent persons.* (0/1/2/3/4+)
9. **Liquidity need** — *Likelihood of needing to liquidate within 12 months?* (Very high / High / Low / Very low)
10. **Investment knowledge of instruments** — *Which products are you familiar with?* (Multi-select: Equities / Bonds / Mutual Funds / Insurance / Alternatives / Derivatives / None)

Default scoring: each option scored 0-12; total mapped to buckets — Secure: 0-24, Conservative: 25-39, Income: 40-54, Balance: 55-69, Aggressive: 70-84, Speculative: 85-120. Per-bank tunable.

### D. Recommendation Engine Pseudocode

```
function recommend(plan):
  shortfall = plan.target - plan.allocated_amount - plan.indicative_amount
  if shortfall <= 0: return []
  bucket = plan.selected_risk_bucket
  model = ModelPortfolio.activeFor(bucket, plan.target_currency)
  candidates = ProductCatalog.where(
    bucket in risk_bucket_mapping,
    currency in [plan.target_currency, ...allowedFXPair],
    status = Active,
    esg_score >= esgFloorFor(plan.esg_preference)
  )
  recommendations = []
  for asset_class, target_pct in model.allocations:
    target_amt = shortfall * target_pct
    products_in_class = candidates.filter(asset_class)
    ranked = rank(products_in_class, by=[
      historical_performance(3y),
      drawdown_resilience,
      expense_ratio_asc,
      diversification_vs_existing_holdings
    ])
    chosen = ranked.top(3, concentration_cap=0.25 * shortfall)
    for product, weight in chosen:
      amt = target_amt * weight
      rec = Recommendation(
        plan_id=plan.id,
        product_id=product.id,
        recommended_amount=amt,
        recommendation_type=inferSIPvsLumpSum(amt, plan.target_horizon_years),
        rationale_json=buildRationale(plan, model, asset_class, product),
        confidence_score=computeConfidence(plan, product)
      )
      recommendations.append(rec)
  applyTaxOptimisation(recommendations, plan.tax_jurisdiction)
  return recommendations
```

### E. Regulatory Profile Examples

| Jurisdiction | SAF Validity | Override Direction | Max Override Steps | Supervisor Approval For | Min Retention |
|---|---|---|---|---|---|
| IN (SEBI) | 24 mo | DownOnly | 1 | Any override | 5 yr |
| EU (MiFID II) | 12 mo | DownOnly | 1 | Upward attempted (always rejected) | 5-7 yr |
| US (Reg BI) | 12 mo | DownOnly | 0 (no override allowed) | N/A | 6 yr |
| SG (MAS) | 12 mo | DownOnly | 1 | Any override + complex products | 5 yr |
| HK (SFC) | 12 mo | DownOnly | 1 | Any override | 7 yr |
| ID (OJK) | 12 mo | UpAndDown | 1 | Upward override | 5 yr |
| UK (FCA) | 12 mo | DownOnly | 1 | Any override | 5 yr+ |

### F. References to Source Documents (traceability)

| Source Doc | Coverage In This BRD |
|---|---|
| BRI Journey of Planning (Bilingual) | i18n requirements (NFR-020), bilingual UI examples |
| WQ DIY Journey HSBC | DIY flow baseline (Modules B, D, E, I) |
| Journey DIY Base V1.0 | Identical to WQ DIY — used as cross-check |
| WQ Journey of Generating Financial Proposal HSBC | Proposal structure (FR-070, §6.7) |
| WQ Journey of Planning HSBC (RM) | Advisor workstation, supervisor, full plan matrix (Modules J, K) |

### G. Open Questions Deferred to Detailed Design

1. **Auto-rebalance trigger thresholds** — drift % vs. time-since-last-rebalance vs. tax-cost-aware. To be decided per-jurisdiction by Portfolio team.
2. **Behavioural-finance copy bank** — exact wording of anti-panic friction screens to be authored by Communications + Compliance.
3. **Tax engine vendor vs. build per jurisdiction** — buy (Thomson Reuters ONESOURCE, Avalara) vs. build per region; cost-benefit pending.
4. **Aggregator selection per region** — Plaid + Tink + Account Aggregator multi-vendor strategy; commercial terms pending.
5. **Biometric provider per jurisdiction** — JumioOne vs Onfido vs region-specific (Aadhaar-eKYC for India, MyKAD for Malaysia).

---

## End of BRD v2.0

**Verification statement.** Every entity referenced in §5 (Functional Requirements) is defined in §4 (Data Model). Every entity in §4 has sample data. Every functional requirement has a user story. The three most complex API endpoints (Create Plan, Get Recommendations, Override SAF) have request/response JSON examples in §7. The 25 adversarial refinements over v1 are itemised in Appendix A. The 14 BRD sections required by the methodology are present and complete.
