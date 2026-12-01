## x) Read and summarize

Traficom: [Cybermeter - User guide](https://terokarvinen.com/kybermittari/files/Kybermittari_Cybermeter_User_Guide_V1.pdf):
- Summary and checklist of the assessment process (p 10)
  - 5.1 Initiate assessment (the management team)
    - defines the object of the assessment.
    - appoint an assessment sponsor + an assessment facilitator.
  - 5.2 Prepare for assessment (sponsor + facilitator)
    - define the operating area to be assessed and critical dependencies i.e systems, processes, data assets.
    - identify the specialists required from the organisation, the assessment method, schedule.
  - 5.3 Conduct assessment
    - facilitator + other participants conduct the assessment based on the selected assessment method using the Cybermeter self-assessment tool.
  - 5.4 Identify development activities (facilitator + other participants)
    - facilitator analyses the assessment results.
    - facilitator + other participants define the target level, identify and prioritise the development activities.
  - 5.5 Perform activites and update assessment
    - the organisation carries out the development activities, updates the assessment, launches a reassessment process if required.
- 3 Cybermeter maturity model (p 11-14):
  
  4 maturity indicator levels (0–3):
    - Level 0: Activities do not meet basic requirements.
    - Level 1: Activities meet basic requirements, mainly ad hoc.
    - Level 2: documented processes and practices, sufficient resources and skills, defined roles and responsibilities.
    - Level 3: steered by the organisation’s policies, set and monitored performance goals, organisation’s standards documented processes and practices, continuous development.
  - 3.1 Key concepts

  4 concepts:
    -Capability the organisation’s ability to achieve cybersecurity objectives using a combination of processes, people/skills, and information/systems.
    - A maturity model evaluates how systematically and effectively cybersecurity activities are performed.
    - Cybermeter uses 4 maturity levels 0–3 across 11 separate domains.
    - Operating area: the critical service or function being assessed, including the processes, systems, and data needed to provide it.
      
  - 3.2 Domains, objectives and practices

  11 cybersecurity domains, 52 objectives set for each domain (generally 3–5 per domain) and practices:
  - Domains: (in recommended order) critical services protection, risk/dependencies/asset, change, configuration/identity and access/threat and vulnerability mgmt, situational awareness, event and incident response, workforce mgmt, cybersec architecture, cybersec program mgmt.
  - The actual assessment is performed through practices. These describe concrete cybersecurity activities and are associated with particular maturity levels.
  - 2 broad types of objectives:
    - Cybersecurity objectives: what the organisation should do to protect itself from cyber threats.
    - General management objectives: how systematically and sustainably those activities are managed.
   
      Level 1 does not require formalised management processes. Those become important at Levels 2 and 3.

  - 3.3 How the maturity level is calculated
    Cybermeter scores maturity from 0 to 3 using three steps.
    
      1. Assess each practice
        Each practice receives one of four responses: Not implemented, Partly implemented, Mostly implemented, Completely implemented. For the calculation, Mostly implemented and Completely implemented count as implemented.
    
      2. Calculate each objective's maturity
        The requirements are cumulative:
        
          - Level 1: 100% of Level 1 practices must be implemented.
          - Level 2: 100% of Level 1 + more than 50% of Level 2 practices.
          - Level 3: 100% of Levels 1 and 2 + more than 50% of Level 3 practices.
        
        So advanced practices cannot compensate for missing basic practices.
      
      3. Calculate the domain maturity
        The domain receives the maturity level of its lowest-scoring objective. For example: Objective A = 3, Objective B = 2, Objective C = 1 → Domain maturity = 1
        
        This deliberately follows a weakest-link principle. A domain cannot be considered mature if one important objective remains substantially weaker than the others.
- The Cybermeter maturity report (p 23)
  - A detailed picture of how mature an organisation's cybersecurity is across 11 areas and where improvement is needed.
  - It exposes weaker objectives within each cybersecurity domain, making it useful for planning concrete development actions.
  
Traficom: [Kybermittari spreadsheet](https://terokarvinen.com/kybermittari/files/Kybermittarin%20arviointity%C3%B6kalu_v2.1_20230829.xlsx) (The actual tool)

  Summary → Domain sheets → Objectives → Practices/questions → Maturity results → Improvement areas
  
  The tool is to support discussion among different organisational stakeholders, show where the organisation is mature and where cybersecurity development should be prioritised.
  
  - The workbook's language, Finnish or English, can be selected from the Summary sheet.
  - Most of the workbook is dedicated to assessing the 11 different Cybermeter cybersecurity domains.
  - Each domain contains objectives and concrete cybersecurity practices/questions.
  - The organisation assesses how well each practice is implemented, rather than simply answering whether cybersecurity is "good" or "bad".
  - The answers are combined to produce the organisation's maturity results to see which cybersecurity areas are relatively mature and which contain gaps that need attention.
  - check [Tero's short Kybermittari page](https://terokarvinen.com/kybermittari/) if you need extra material.

## a) Make-belief analysis
247 is a fintech startup with a payments app, a cloud platform and weekly releases. The company is running a Cybersecurity maturity workshop using Kybermittari self-assessment tool v2.1. The workshop follows the Kybermittari user guide. Chosen domain for the workshop: THIRD-PARTIES, objective 1 Identify and Prioritize Third Parties, and objective 2: Manage Third-Party Risk. 

### 247 Cybermeter Workshop: THIRD-PARTIES
 
#### Objective 1: Identify and Prioritize Third Parties. Practice 1b: Third parties with access to, control of, or custody of important IT, OT or information assets are identified

**External facilitator:** Can 247 produce one complete list showing which third parties have access to production systems, merchant data, payment-related information or administrative accounts?

**CTO:** We can identify many of them from our identity system, privileged accounts and cloud configuration. Some support providers have administrative or customer-data access.

**Procurement and compliance manager:** Contracts and data-processing agreements also identify suppliers that process personal or merchant information.

**CEO:** Can we combine those sources and immediately see every supplier, the information held by the supplier and the level of access?

**CTO:** Not reliably. The information exists in separate places. We do not have one maintained register linking each supplier to systems, data, privileges and asset ownership.

**Head of People:** The same applies to HR providers. We know which services process employee data, but this is recorded separately from the technical access information.

**External facilitator:** Because the practice is incomplete across the company, a planned consolidated register cannot be counted. Score 2?

**Procurement and compliance manager:** Agreed.

**Decision: 2 - Partially implemented.**

**Comment:** Relevant information exists in identity-management records, contracts and data-processing documentation, but there is no complete third-party access and data-custody register.

---

#### Objective 1: Identify and Prioritize Third Parties. Practice 1d: Third parties are prioritized according to established criteria

**External facilitator:** How does 247 determine which suppliers require the most attention?

**CTO:** We informally treat the cloud provider, payment partners and identity provider as critical because a disruption or compromise could directly affect the payment service.

**CEO:** Those suppliers receive more management attention, especially during incidents and major platform changes.

**Procurement and compliance manager:** The weakness is that we do not have documented criteria. We have not consistently scored suppliers according to service criticality, data sensitivity, privileged access, substitutability or contractual leverage.

**Head of People:** This means two teams might classify the same type of supplier differently.

**External facilitator:** Recognizing critical suppliers is useful, but the practice specifically requires established criteria. The informal understanding does not meet the full requirement.

**CEO:** Then the current answer should be 2. We should not score the future model that we intend to introduce.

**Decision: 2 - Partially implemented.**

**Comment:** Critical suppliers are recognized informally, but documented scoring criteria and consistent supplier tiers are missing.

---

#### Objective 2: Manage Third-Party Risk. Practice 2f: Cybersecurity requirements are formalized in agreements with suppliers and other third parties

**External facilitator:** Do supplier agreements consistently include requirements such as vulnerability notification, incident reporting and incident-related service levels?

**Procurement and compliance manager:** Some key contracts contain confidentiality, data-protection, security and breach-notification clauses.

**CTO:** Requirements are stronger in our major cloud and payment relationships. However, we do not have a standard cybersecurity schedule that is attached to all higher-risk contracts.

**CEO:** Do all critical contracts define how quickly the supplier must inform us about a vulnerability or security incident?

**Procurement and compliance manager:** No. The wording differs considerably. Some agreements refer to notification without a specific period, while others rely on the supplier’s standard terms.

**CTO:** We also do not consistently include access-control expectations, evidence rights, recovery requirements or cooperation during incident investigation.

**External facilitator:** Because the clauses are only present in some agreements and are not standardized, score 2 is appropriate.

**Decision: 2 - Partially implemented.**

**Comment:** Some key agreements contain security and incident provisions, but vulnerability notification, incident-service-level and assurance requirements are not standardized.

---

#### Objective 2: Manage Third-Party Risk. Practice 2g: Suppliers and other third parties periodically attest to their ability to meet cybersecurity requirements

**External facilitator:** Does 247 periodically ask critical suppliers to confirm that they continue to meet the company’s cybersecurity requirements?

**Procurement and compliance manager:** We review contracts at renewal and sometimes download updated certificates or security reports from supplier trust centres.

**CTO:** We do not run a scheduled annual assurance process. There is no recurring questionnaire, attestation, evidence review or documented acceptance of residual supplier risk.

**CEO:** We have discussed introducing an annual review for critical suppliers.

**External facilitator:** The planned review cannot affect today’s answer. Is there an operating periodic attestation process at present?

**Procurement and compliance manager:** No.

**Decision: 1 - Not implemented.**

**Comment:** No recurring third-party attestation or assurance cycle is operating. Planned questionnaires and future annual reviews do not count as implementation.
<img width="1514" height="910" alt="image" src="https://github.com/user-attachments/assets/7ebe06aa-e6db-488c-af99-53fd9c5141ae" />


## b) Sucks or succeeds
When the goal is to complete the spreadsheet, it's not so useful. Useful when it is used as a tool for finding weaknesses, creating shared understanding, and deciding what the organisation should improve next.

## c) Competition

| | Kybermittari | CIS Controls |
|---|---|---|
| **Main idea** | Assess cybersecurity maturity | Implement practical security defenses |
| **Best question** | How mature are we? | What should we actually implement? |
| **Strength** | Structured maturity assessment | Concrete and prioritized |
| **Weakness** | Can become a box-ticking exercise | Less focused on organizational maturity |

[CIS Controls v8.1](https://www.cisecurity.org/controls/v8) takes a more practical approach. It consists of prioritized cybersecurity safeguards aimed at defending against common attacks.

153 Safeguards are organized into 3 Implementation Groups and CIS recommends that every organization begin with IG1:

- IG1: basic/essential cyber hygiene
- IG2: additional safeguards for organizations with greater complexity and risk
- IG3: the complete set for organizations requiring more advanced protection

### Benefits compared with Kybermittari

- Concrete and action-oriented. Instead of primarily asking how mature the organization is, CIS provides specific safeguards to implement.
- Prioritization is built in. A smaller or less mature organization can start with IG1 rather than attempting everything simultaneously.
- The controls can also be mapped against frameworks including NIST CSF 2.0 and ISO/IEC 27001:2022.

### Downsides

Primarily a set of security controls, rather than the type of organizational maturity assessment that Kybermittari provides.
Consequently, it may be better at answering "What security measures should we implement?" than "How mature is our overall cybersecurity management?"
