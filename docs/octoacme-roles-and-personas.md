# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## QA / Testing

### Role Summary
QA/Testing validates that delivered work meets acceptance criteria and quality expectations. Depending on team size, this may be a dedicated role or a responsibility shared across the team.

### Responsibilities
- Review acceptance criteria and help make them testable
- Plan and execute appropriate unit, integration, end-to-end, and exploratory testing
- Record defects with clear reproduction details and impact
- Verify fixes and report residual quality risks before release
- Collaborate on test coverage and quality practices throughout delivery

### Goals
- Detect important issues early
- Provide reliable evidence that work meets agreed acceptance criteria
- Help the team release with confidence

### Typical Communication
- Test plans, defect reports, and release-readiness updates
- Collaboration with Developers during implementation and review
- Coordination with Product Managers on acceptance and edge cases

### Interactions With Existing Roles
- Partners with Developers to design testable changes, investigate defects, and verify fixes
- Works with Product Managers to clarify acceptance criteria and expected behavior
- Shares quality risks and release-readiness evidence with the Project Manager and Release Manager

---

## Release Manager / Release Coordinator

### Role Summary
The Release Manager coordinates release planning and readiness so approved changes can be deployed, verified, and communicated safely. This role coordinates the process; technical deployment and rollback execution remain with the designated engineering or operations owners.

### Responsibilities
- Maintain the release schedule, scope, and readiness checklist
- Coordinate confirmation of acceptance criteria, passing CI and security checks, release notes, smoke tests, and rollback or mitigation plans
- Confirm owners for deployment, post-deployment verification, and support handoff
- Coordinate release communications and capture issues or follow-up actions

### Goals
- Make releases predictable, observable, and well-coordinated
- Surface readiness gaps and unresolved risks before deployment
- Ensure stakeholders and support teams know what is changing and when

### Typical Communication
- Release plans, readiness reviews, deployment schedules, and status updates
- Release notes and stakeholder/support announcements
- Post-deployment verification and follow-up summaries

### Interactions With Existing Roles
- Partners with the Project Manager on schedule, dependencies, risks, and release coordination
- Aligns with the Product Manager on release scope, customer impact, and announcement timing
- Coordinates with Developers and QA/Testing on technical readiness, test results, smoke tests, and verification
- Confirms operational handoff with Support/Operations; escalates unresolved readiness or rollback decisions to the designated accountable owner

---

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master / Delivery Facilitator helps the delivery team work effectively by facilitating agreed team practices and addressing impediments. This role supports, rather than replaces, the Project Manager's delivery coordination or the Product Manager's prioritization authority.

### Responsibilities
- Facilitate team ceremonies and working agreements as appropriate to the team's delivery approach
- Help identify and remove team-level impediments, escalating cross-team blockers to the Project Manager
- Support transparent backlog flow and continuous improvement
- Encourage constructive collaboration and make process concerns visible

### Goals
- Help the team maintain a sustainable, predictable flow of work
- Reduce avoidable delays and improve collaboration
- Turn retrospectives into a small number of actionable improvements

### Typical Communication
- Standups, planning sessions, retrospectives, and blocker discussions
- Team working agreements and improvement actions
- Escalations and coordination with the Project Manager

### Interactions With Existing Roles
- Works with the Project Manager to surface dependencies and resolve or escalate blockers without taking ownership of project status or stakeholder commitments
- Supports the Product Manager by helping the team understand prioritized work and clarify readiness; does not set product priority
- Helps Developers and QA/Testing coordinate day-to-day work and improve collaboration

---

## Security / Privacy Lead

### Role Summary
The Security / Privacy Lead advises the team on security and privacy requirements, risks, and review needs throughout delivery. The role coordinates specialist input and does not replace formal security, privacy, or compliance approval where required.

### Responsibilities
- Identify applicable security, privacy, and data-handling requirements with relevant specialists
- Advise on threat modeling, risk assessment, and appropriate security or privacy testing
- Review or coordinate review of proposed designs and release changes for security and privacy concerns
- Track findings, mitigations, exceptions, and required escalations

### Goals
- Identify and address security and privacy risks early
- Make security and privacy requirements clear and testable
- Ensure unresolved high-impact concerns reach the accountable decision-makers

### Typical Communication
- Security/privacy requirements, threat-model discussions, review findings, and risk updates
- Coordination with Developers, QA/Testing, and relevant security or privacy specialists
- Escalations and release-readiness input

### Interactions With Existing Roles
- Partners with Developers and technical leads to make requirements actionable and incorporate mitigations into designs
- Works with QA/Testing to plan and interpret security/privacy validation
- Coordinates with the Product Manager on data use and customer impact, and with the Project Manager on risk tracking and escalation
- Provides release-readiness advice to the Release Manager; formal approval remains with the designated authority

---

## Technical / Architecture Lead

### Role Summary
The Technical / Architecture Lead guides technical design and integration decisions for the project, helping the team make maintainable choices that fit the agreed outcomes and constraints.

### Responsibilities
- Provide technical direction and document significant design decisions
- Identify architectural, integration, and technical dependencies and risks
- Support Developers with design reviews and resolution of complex technical issues
- Explain technical options, constraints, and trade-offs to product and project decision-makers

### Goals
- Deliver a coherent, secure, and maintainable technical solution
- Reduce integration surprises and costly rework
- Ensure technical decisions are visible and understood by the team

### Typical Communication
- Architecture notes, design reviews, and technical decision records
- Integration and dependency discussions with Developers and partner teams
- Feasibility and trade-off discussions with Product and Project Managers

### Interactions With Existing Roles
- Collaborates with Developers on implementation patterns, reviews, and technical risks without displacing their ownership of implementation
- Works with the Product Manager to explain feasibility and trade-offs affecting outcomes or scope
- Works with the Project Manager to identify dependencies, sequencing needs, and risks
- Coordinates with QA/Testing and the Security / Privacy Lead to incorporate testability, security, and privacy into design

---

## Change Manager / Enablement Lead

### Role Summary
The Change Manager / Enablement Lead prepares affected users and stakeholders to adopt a change by coordinating communications, training, and readiness activities.

### Responsibilities
- Assess who is affected by a change and what support they need
- Plan and coordinate training, documentation, communications, and readiness activities
- Identify adoption risks and feedback channels
- Work with the team to define and monitor appropriate adoption measures

### Goals
- Help affected groups understand and adopt changes successfully
- Reduce avoidable disruption and confusion during rollout
- Feed adoption feedback into product and delivery decisions

### Typical Communication
- Change-impact assessments, enablement materials, and readiness updates
- Stakeholder communications and training sessions
- Adoption feedback and measurement summaries

### Interactions With Existing Roles
- Aligns with the Product Manager on target users, intended outcomes, and adoption measures
- Coordinates with the Project Manager on timelines, dependencies, and stakeholder communication
- Partners with the Release Manager to sequence announcements and enablement with deployment
- Works with Developers and QA/Testing to ensure guidance reflects actual behavior and known limitations

---

## Support / Operations Representative

### Role Summary
The Support / Operations Representative brings production support and service-operability needs into planning and delivery, and helps ensure teams are ready to support changes after release.

### Responsibilities
- Identify monitoring, alerting, capacity, reliability, and support requirements
- Review operational procedures, runbooks, and support documentation for readiness
- Confirm ownership and escalation paths for post-release issues
- Provide operational feedback during release planning and after deployment

### Goals
- Make changes supportable and observable in production
- Reduce avoidable incidents and improve response readiness
- Ensure support teams receive timely, useful handoff information

### Typical Communication
- Operational readiness reviews, runbooks, dashboards, and incident updates
- Handoff discussions with Developers, QA/Testing, and the Release Manager
- Feedback on production behavior and recurring support needs

### Interactions With Existing Roles
- Works with Developers and the Technical / Architecture Lead on observability, reliability, and operational design
- Coordinates with QA/Testing on relevant operational and smoke-test scenarios
- Partners with the Release Manager on deployment readiness, verification, and support handoff
- Shares production risks and incidents with the Project Manager and Product Manager so delivery coordination and product decisions can respond appropriately

---

## Role Assignment and Collaboration

- A person may hold more than one role on a small project, but each responsibility and decision should have a clearly named owner.
- These personas describe common responsibilities; teams should adapt assignments to project size, context, and organizational policy.
- Specialist advice and coordination do not imply approval authority. Teams should document who makes final product, technical, security, release, and operational decisions when those boundaries matter.
- Project Managers coordinate delivery, risks, dependencies, and communications across roles; Product Managers own product outcomes and prioritization. Supporting roles should make their handoffs and escalations explicit without duplicating those accountabilities.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
