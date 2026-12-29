<div align="center">

# STRATUM

### Intelligent Building Automation Platform

**Intelligent Building Service Management and Demand Optimization for High-Rise Residential Campuses**

*Honeywell High-Rise Campus Engineering Challenge · Building Automation (BA)*

<img src="docs/assets/stratum-platform.webp" alt="STRATUM platform: Twin, Energy, Health, Control, Resilience and Command" width="970">

</div>

> **Project status: Planning / pre-implementation.** This README is the shared engineering brief for contributors before the simulation is built. Architecture, interfaces, scenarios and evaluation methods below are proposed specifications, not implemented features or demonstrated results. Update this document as milestones are completed; link evidence rather than claiming unverified performance.

## Contents

- [1. Project overview](#1-project-overview)
- [2. Campus and system boundaries](#2-campus-and-system-boundaries)
- [3. Operating problem and approach](#3-operating-problem-and-approach)
- [4. STRATUM platform](#4-stratum-platform)
- [5. System architecture](#5-system-architecture)
- [6. Phase 1 — operational digital twin](#6-phase-1--operational-digital-twin)
- [7. Scenarios and control philosophy](#7-scenarios-and-control-philosophy)
- [8. Analytics, forecasting and equipment health](#8-analytics-forecasting-and-equipment-health)
- [9. Data and engineering assumptions](#9-data-and-engineering-assumptions)
- [10. Evaluation and KPIs](#10-evaluation-and-kpis)
- [11. Cybersecurity and safety](#11-cybersecurity-and-safety)
- [12. Honeywell challenge alignment](#12-honeywell-challenge-alignment)
- [13. Development roadmap and acceptance checklist](#13-development-roadmap-and-acceptance-checklist)
- [14. Repository structure and collaboration](#14-repository-structure-and-collaboration)
- [15. Pilot and scale-up](#15-pilot-and-scale-up)
- [16. References and limitations](#16-references-and-limitations)

## 1. Project overview

STRATUM is a proposed human-supervised building automation platform for a high-rise residential campus. It combines a campus-scale operational digital twin, energy and demand forecasting, equipment-condition analytics, supervisory scheduling, resilient service recovery and a facility operator's command view.

The project asks:

**How can a campus operate shared building services more efficiently and reliably by observing their actual operating state, anticipating demand, detecting abnormal equipment behaviour and coordinating approved control decisions — without compromising local protection, service availability or human authority?**

The primary demonstration is everyday operation: common-area lighting and basement ventilation should operate when needed, not merely according to an inflexible schedule. A demand-aware supervisory layer uses observed or forecast operating conditions to recommend changes within configured limits, while the local building controller remains responsible for safe execution. The outcome is evaluated against a credible conventional operating strategy.

The secondary demonstrations are equipment anomaly detection, degraded operation and coordinated restoration following a simulated power interruption. These illustrate how the same platform behaves when operating conditions are no longer normal.

STRATUM is **not** a power-distribution automation system, an electrical protection scheme, a fire-control system or an autonomous AI controller. It is a Building Automation (BA) project that supervises eligible building services and their operating schedules, monitors electrical demand and provides evidence-based recommendations to facility staff.

The project is deliberately structured as a simulation-first engineering effort. We will establish a measurable, repeatable baseline model first, then integrate intelligence only where it changes a defined decision and produces an auditable outcome.

## 2. Campus and system boundaries

The campus design basis follows the supplied *Future-Ready High-Rise Campus — Four-Group Engineering Challenge* guide.

| Item | Exercise assumption |
| --- | --- |
| Residential towers | 5 (Tower A–E; proposed identifiers) |
| Storeys per tower | 35 |
| Flats per storey | 4 |
| Flats per tower | 35 × 4 = 140 |
| Flats across campus | 5 × 140 = 700 |
| Detailed simulation | One representative tower, with equivalent configurable models for the other four |
| Study boundary | Shared/common building services and campus-level supervision |

The tower and flat counts are guide assumptions, not verified site measurements. Actual occupied floors, refuge and service levels, layouts, equipment capacities, operating hours and occupancy must be confirmed before any site-specific calculation.

### In scope

| System | STRATUM role | Rationale |
| --- | --- | --- |
| Common-area lighting | Observe circuits/zones, recommend or simulate approved schedule changes, respect illumination constraints and manual override | Reduce avoidable operating hours |
| Basement/parking ventilation | Monitor air quality, fan state, runtime and power; recommend bounded staging or schedule adjustments | Match operation to demand while maintaining required ventilation |
| Electrical metering | Monitor tower and campus demand, energy and data quality; identify peaks and provide forecasting inputs | Energy visibility and decision support |
| Selected fan/motor equipment | Condition monitoring through available current, power, runtime, speed, temperature, vibration or alarm feedback | Detect suspected deterioration and prioritise inspection |
| Campus alarms and operator response | Aggregate events, identify duplicates or related alarms, acknowledge and escalate, track action status | Improve visibility and operational response |
| Service restoration | Recommend staggered timing for eligible non-life-safety building services after simulated power restoration | Limit coincident demand while restoring required services |

### Out of scope

- Apartment-level devices, private resident data and intrusive occupancy tracking. Use anonymised aggregate occupancy proxies.
- Switching feeders or breakers, grid dispatch, electrical protection, power-quality certification, load shedding of private flats and redesign of power distribution.
- Direct write access to fire/life-safety systems, emergency lighting, lift safety chains or security protection. Such assets, if included at all, appear as read-only status interfaces.
- Water treatment and hydraulic/process design, pressure-zone control and pump-plant protection (primary PA scope). A service availability/status interface may be represented; no replacement of local pump protection.
- Unauthorised field equipment operation, real setpoint changes or network access. All commands during this challenge prototype operate in simulation only.

## 3. Operating problem and approach

A large residential campus contains parallel, distributed equipment and multiple facility responsibilities. Different towers may have their own controllers, schedules and alarms; the facility team must still understand the campus as a whole. Fixed schedules may run equipment unnecessarily when occupancy or actual demand differs from expectations. Equipment faults may be noticed only after a complaint, a local alarm or an inspection. Following an interruption, eligible services may become ready simultaneously.

These are **hypotheses to investigate**, not documented claims about the challenge site. We must map current practice at one representative tower using authorised observations, equipment lists, trends, logbooks and/or staff interviews. Record what is actually measured, who acts, what remains manual, and what cannot be verified.

### Conventional versus intelligent operation

| Aspect | Conventional comparison case | STRATUM comparison case |
| --- | --- | --- |
| Lighting | Credible fixed time schedule with local/manual intervention | Schedule adjustment based on occupancy proxy, allowable hours and illumination requirements |
| Ventilation | Existing fixed schedule or threshold/staged rule, with required minimum ventilation | Forecast- or demand-aware staging/scheduling within the same air-quality and local control constraints |
| Energy visibility | Meter values and retrospective review | Measured trends, predicted future demand and explicit recommendations |
| Equipment health | Baseline fixed threshold or periodic inspection | Anomaly score, supporting evidence and technician inspection advisory |
| Restart following outage | Fixed staggered service restart respecting local interlocks and headroom | Demand-aware ranking/timing of eligible service starts, subject to exactly the same protections |
| Missing/stale data | Existing safe local sequences remain available | Mark uncertain/stale data, inhibit affected new optimisation commands, alert operator and fall back locally |

The conventional comparator is deliberately not a weak or unsafe straw man. It uses reasonable schedules, thresholds, safe limits and staggered restoration. Both strategies are evaluated on identical external conditions, plant model, starting state and protection rules.

### Decision loop

```mermaid
flowchart LR
    A["Building services / sensors"] --> B["Quality-checked telemetry"]
    B --> C["Baseline model + analytics"]
    C --> D["Recommended action + rationale"]
    D --> E{"Authorised operator / policy"}
    E -->|Approve| F["Local controller: permissives + limits"]
    E -->|Defer / reject| G["Retain valid local operation"]
    F --> H["Simulated equipment response"]
    H --> B
    H --> I["KPI and event evidence"]
    G --> I
```

The implementation must connect **problem → engineering model → data → analytics or AI → decision → authorised action → human role → KPI → cyber and safety guardrails**. A dashboard, mockup or chart alone is not sufficient.

## 4. STRATUM platform

The six names in the project identity graphic describe logical responsibilities, not six independently deployed applications. Build a small integrated system first, with clear interfaces that can later be separated if useful.

| Module | Purpose | Inputs | Outputs / responsibility |
| --- | --- | --- | --- |
| **Stratum Twin** | Campus and equipment simulation | Weather, operating schedules, occupancy proxy, asset configuration, scenario events, approved setpoints | Time-stamped simulated states, power/energy, feedback, alarms and reference truth |
| **Stratum Energy** | Demand forecasting and optimization | Historical load, calendars, schedules, occupancy/air-quality indicators, Twin telemetry and constraints | Forward demand profile, uncertainty/error, energy-aware schedule or staging recommendation |
| **Stratum Health** | Equipment anomaly detection | Asset runtime, current/power, speed, temperature, vibration if available, command/feedback, alarm/event history | Anomaly score, probable contributing evidence, severity, inspection advisory and assessment against known events |
| **Stratum Control** | Supervisory control and scheduling | Approved strategy, demand forecast, state quality, service requirements, equipment permissives | Bounded proposal, operator approval request, validated simulated command and acknowledgement |
| **Stratum Resilience** | Failure handling and service recovery | Outage status, stale/missing telemetry, network status, command feedback, availability and local permissives | Degraded-mode state, alerts, conservative fallback, restart eligibility and recovery confirmation |
| **Stratum Command** | Operator interface and analytics | Common telemetry, trends, forecast, anomaly/advisory, pending commands, alarms and KPI results | Campus overview, tower drill-down, explanation, approve/defer/override controls, acknowledgements, audit history and comparison scorecard |

**Ownership rule:** Twin owns the simulated physical state; Control owns the supervisory decision workflow; local controller logic owns the final simulated permissive check; Command never edits equipment state directly. Energy and Health produce analytical outputs and proposals, not unrestricted actuator commands. Resilience can veto an unsafe or insufficiently informed proposal.

## 5. System architecture

The proposed architecture follows the guide's five BA layers: field, local control, network/integration, supervision and operations. Use explicit interfaces even in a single-machine simulation.

```mermaid
flowchart TB
    subgraph Field["1 · Field / simulated plant"]
        T["Five-tower operational twin"]
        M["Meters, sensors, lighting, fans"]
        T --- M
    end
    subgraph Local["2 · Local control"]
        L["Local schedule, feedback, limits and interlocks"]
    end
    subgraph Integration["3 · Network / integration"]
        A["Simulation adapter / telemetry gateway"]
        D["Time-series, events, quality checks"]
    end
    subgraph Supervisory["4 · Supervision"]
        E["Stratum Energy"]
        H["Stratum Health"]
        C["Stratum Control"]
        R["Stratum Resilience"]
    end
    subgraph Operations["5 · Operations"]
        U["Stratum Command"]
        O["Facility operator / technician"]
    end
    M -->|Sensor values / state| L
    L -->|State + acknowledgement| A
    A --> D
    D --> E
    D --> H
    D --> R
    E -->|Proposal| C
    H -->|Advisory| U
    R -->|Veto / recovery eligibility| C
    D --> U
    C -->|Reason + approval request| U
    U <-->|Review / approve / defer / override| O
    U -->|Authorised decision| C
    C -->|Bounded command| A
    A --> L
    L -->|Only permitted action| M
```

Arrows represent logical data or command flow, not physical network wiring. In Phase 1, a local adapter may implement the sensors, local controller and field interface in software. A real deployment would require an authorised BMS gateway, point mapping, safety review, protocol configuration and commissioning. BACnet/IP (or another supported field protocol) is a potential integration interface, not a currently implemented connection.

### Minimum logical interfaces

| Interface | Suggested payload / invariant |
| --- | --- |
| Telemetry | Timestamp, tower ID, asset ID, point/tag, value, unit, quality, source; never silently replace missing values with zero |
| Scenario event | Scenario ID, simulation time, event type, target asset/point, severity, parameters |
| Recommendation | Recommendation ID, target, reason, proposed action/value, expected effect, confidence or uncertainty, validity interval, constraints |
| Command | Actor/authority, recommendation ID, requested action, target, request time, expiry, mode, validation result |
| Equipment feedback | Command correlation ID, actual state/value, feedback timestamp, success/reject reason and quality |
| KPI output | Run ID, scenario, strategy, measurement window, units, data/config version, computed metric and validity flags |

Agree on these contracts before building individual modules. The interface may begin as Python data structures, CSV/JSON and function calls. A service/API layer is optional when integration needs actually justify it.

## 6. Phase 1 — operational digital twin

**First priority: a working interactive simulation for the 6 January 2027 faculty showcase.** Do not start by building a large dashboard, training models or implementing a production backend. First make the campus model behave predictably and produce trustworthy traces for the rest of the team.

### 6.1 What the simulation must represent

- One detailed representative tower with common-area lighting zones, basement/parking ventilation, electrical metering, occupancy proxy and at least one monitored fan/motor.
- Four further towers configured as equivalent instances; differences such as schedules, load size or occupancy must be explicit scenario parameters rather than undocumented variations.
- Time progression through normal occupied and low-occupancy periods, day/night transitions, changes in ventilation demand and a configurable simulated interruption/recovery event.
- Equipment states (e.g., OFF, STARTING, RUNNING, FAULT, LOCAL/MANUAL), requested versus actual state, runtime, demand and relevant operating constraints.
- A campus demand aggregate built from tower meters plus explicitly modelled shared loads. Avoid double-counting equipment submeter consumption.
- A basic operator view with campus and tower status, live trends, scenario selection/reset, baseline/intelligent comparison and event/command feedback. A 2D schematic is enough; 3D is optional, not an engineering requirement.

### 6.2 Model fidelity and simulator selection

The earlier recommended candidate is **EnergyPlus + OpenStudio with a Python integration adapter** for building physics, schedules, ventilation and energy simulation. BOPTEST can be explored for control benchmarking; URBANopt is a possible later campus-scaling path. These are candidates, not adopted dependencies.

The selected engine must support repeatable runs, externally readable state, bounded feedback/control or reproducible scenario inputs, documented model assumptions, exportable time-series and a practical setup for all team members. Assess whether a building-energy engine supports the required asset-level control at the intended timestep; where it does not, use a documented discrete equipment/control model alongside it. Do not pretend a visual building model inherently simulates real equipment or controller interlocks.

A simplified operational model is acceptable for the first milestone if its physics, limitations and input parameters are published. An industry-recognised engine is preferred where it can be integrated within the schedule. Do not postpone a reproducible engineering test merely to complete a 3D campus.

### 6.3 Minimum engineering model

A first version may express campus demand as:

```text
P_campus(t) = Σ P_tower(t) + P_shared(t)
P_tower(t)  = Σ P_eligible_assets(t) + P_other(t)
E_window    = Σ P_campus(t) × Δt_hours
```

Use increments with consistent units (kW, h, kWh). Lighting can use explicit circuit capacity × operating state (or allowed dimming level). Ventilation should model at minimum fan staging/speed and associated power, with a documented approximation for air-quality response or external demand. If variable-speed fan affinity laws are used, document their applicable assumptions and do not extrapolate blindly. Every model parameter should have a source, a unit and an uncertainty/assumption label.

Maintain separate records of building-service requirements and controllable load. Meter demand limits, start power, operating envelopes and ventilation minima must be configured/labelled as exercise assumptions or drawn from approved engineering evidence. No actual site rating or regulatory setpoint is asserted here.

Calibration plan: compare the model's predicted energy and relevant response against permitted measured data from a representative asset/tower, report error and disclose gaps. If no comparable dataset is available, label the model synthetic/unvalidated and demonstrate internal consistency without describing it as calibrated.

### 6.4 Phase 1 outputs

| Deliverable | Completion evidence |
| --- | --- |
| Simulator model + configuration | One detailed tower and five-tower aggregate; documented topology, parameters and time step |
| Baseline controller | Fixed schedules and rule thresholds with credible local protections |
| Initial intelligent policy | A transparent provisional demand-aware rule considering occupancy/air-quality, eligibility and demand cap; clearly labelled as **not trained ML** |
| Scenario runner | Same scenario specification and random seed for both strategies; reset/replay and export |
| Demonstration UI | Campus overview, tower drill-down, equipment states, trends, operator decisions and failure injection |
| Validation | Trace files, manual energy/KPI reconciliation, repeatability test, abnormal-operation/fallback test |
| Collaborator handoff | Simulator setup and execution instructions, configuration schema, known limitations and sample output |

The first interactive showcase is the minimum viable engineering demonstrator. It may use a deterministic forecast proxy or representative sample while ML is being integrated, but it must disclose this; the final ML acceptance item cannot be checked until a trained model produces a held-out forecast and error metric.

## 7. Scenarios and control philosophy

Scenarios must run independently and be replayable, using identical external inputs for each strategy. Store parameters and expected invariants, not just a screenshot of the best case.

| ID | Scenario | What an observer should see | Expected invariant |
| --- | --- | --- | --- |
| S01 | Normal full-day operation | Campus trends and lighting/fan service states; fixed schedule versus demand-aware supervision | Required service remains satisfied; avoidable operation is quantified rather than assumed |
| S02 | Change in ventilation demand or occupancy | Forecast/demand signal changes; a stage/schedule proposal appears with rationale and approval | Minimum ventilation and air-quality guardrails remain active |
| S03 | Tower C fan anomaly | Simulated degradation/abnormal feedback produces an alarm and inspection advisory | No unverified automatic repair, bypass or unsafe shutdown |
| S04 | Campus power interruption and return | Fixed staggered restart versus demand-aware sequencing of eligible services; live demand and recovery timeline | No simultaneous uncontrolled restart; local protection and priority-service constraints apply in both cases |
| S05 | Stale Tower C meter / communication loss | Data quality changes to stale; affected new commands are held; local operation continues according to fallback; operator acknowledges | Invalid data is never treated as safe zero demand; recovery requires fresh data and state verification |
| S06 | Operator approval, rejection and override | Pending proposal, authorisation, rejected command reason or execution/feedback; local/manual status visibly changes | Supervisor cannot override independent protective interlocks |
| S07 | Model error or false alarm | Incorrect forecast or suspect anomaly is surfaced; fallback/technician review, no unsupported action | Confidence/validity is visible; safety constraints do not depend on model accuracy |

Prioritise S01, S03, S04, S05 and S06 for the faculty demo; include S02 when the underlying service model supports it. Extend the validation suite after the simulation is reliable.

### Example normal sequence: ventilation

1. Local controller maintains approved operating rules and exposes current mode, run status and sensor quality.
2. Twin and Energy estimate upcoming demand using relevant observations/forecast. Control computes an eligible staging or schedule proposal within the approved operating envelope.
3. Command presents the proposed change, target, evidence, expected impact, validity interval and any uncertainty.
4. An authorised operator approves or defers the proposal. If automatic bounded mode is later tested, only a separately approved policy with expiry/limits may authorise routine actions.
5. Local controller checks mode, valid sensor/state, availability, minimum runtime/off-time where applicable, required ventilation and permissives.
6. If accepted, the equipment responds and feedback confirms actual state. Failed or missing feedback creates an event; do not mark the command successful merely because it was sent.
7. The event log records the decision, outcome and actor; KPIs use confirmed state and valid measurements.

### Abnormal sequence: service restoration / stale meter

After a simulated supply restoration, independently protected services follow their own approved local sequence. STRATUM ranks only eligible supervised non-life-safety services by required availability, restart constraints and expected incremental demand. The conventional strategy uses a fixed, conservative staggered schedule; the intelligent strategy adapts the proposed timing to valid measured/forecast headroom. Both retain identical permissives.

If Tower C's meter becomes stale, Resilience marks affected estimates unreliable, blocks new demand-dependent starts that require that reading, preserves safe local operation and raises an alarm. Once fresh valid readings return, verify state and pending requests, recompute eligibility and obtain approval before starting. Report both peak demand and time to restore the defined priority services; improvement in one metric must not hide unacceptable degradation in the other.

### Alarm and maintenance workflow

Use consistent asset tags across topology, trends and alarms. An initiating event may generate multiple related notifications; group candidates by shared asset, timing and known state transition, while retaining original events and severity. Alarm states should distinguish active, acknowledged and cleared; maintenance ticket status should distinguish advisory, reviewed and resolved. Acknowledgement is not proof that a fault is cleared. Only an authorised technician validates the suspected issue and decides intervention.

## 8. Analytics, forecasting and equipment health

### 8.1 Stratum Energy — actual ML load forecast

**Decision:** whether an eligible shared-service schedule or staging plan should change to accommodate expected common-load demand while preserving the service requirements.

- Target: future common-service electrical demand in kW, at a defined sampling interval and horizon. The initial suggested horizon is 15–60 minutes, subject to available data and the simulator/control time step.
- Features: lagged load, time of day, day type, schedule, weather and aggregate occupancy/air-quality proxies where available. Use only features that would be known at prediction time.
- Baseline: persistence (last observed load) and/or same-time historical profile; include a fixed schedule/control baseline for the end-to-end comparison.
- ML candidates: a small supervised regression model such as gradient-boosted trees or linear regression with lag/calendar features. Choose using data availability and held-out performance; a larger neural network is not required just to demonstrate AI.
- Validation: chronologically split train/validation/test data, avoid future information leakage, compare prediction versus actual on the same untouched period and show at least MAE in kW (report RMSE or additional metrics if useful). Document forecast exceptions, missing inputs and uncertainty.
- Action: translate a valid forecast into a constrained schedule recommendation, not an automatic unrestricted control decision. If model validity is poor or inputs are stale, fall back to approved local schedules/rules.

The simulated comparison must measure the consequences of the forecast-informed decision; forecast accuracy and operational savings are separate claims.

### 8.2 Stratum Health — anomaly detection and maintenance advisory

**Decision:** which equipment requires inspection and why.

- Start with a single well-defined fan/motor asset, potentially Tower C's ventilation fan.
- Use available power/current, runtime, requested/actual operating state, speed, temperature, vibration and alarms. Optional sensor signals must not be invented as measured data.
- Compare a transparent threshold/rule baseline with a proposed model (e.g., an Isolation Forest or a regression residual model conditioned on operating state). Avoid treating a normal start-up transient or a change in fan operating point as degradation without context.
- Inject labelled synthetic abnormal behaviour in the twin (e.g., increased power at comparable commanded state, failed feedback or abnormal temperature trend). If genuine historical labels are available, reserve a test period or labelled events to evaluate generalisation.
- Display score, suspected contributing signals, affected asset, event timing, model/source limitations, priority and recommended human inspection. This is an advisory, not a diagnosis or failure-time guarantee.
- Compare detection/false-alarm behaviour against known events and the rule baseline; report lead time where a genuine time-to-event label exists, otherwise report detection delay after injected anomaly onset. Do not claim avoided real failures from injected events alone.

### 8.3 Alarm/event analytics

Use original timestamps, asset relationships, command feedback and alarm priority to identify likely event clusters (e.g., supply loss followed by multiple unavailable devices). Display a timeline and the correlation rule with a proposed response priority. Never suppress, downgrade or lose a valid independent safety alarm. Any production alarm-configuration change would require authorisation and validation.

## 9. Data and engineering assumptions

### Source hierarchy

1. **Measured / observed:** authorised BMS trends, meter readings, nameplate or equipment records, alarm logs, operating schedules and site interviews; record source and permission.
2. **Calculated:** documented derivations such as energy from sampled demand or the guide's flat count.
3. **Estimated:** explicitly identified proxy from an available data source or engineering approximation.
4. **Assumed / synthetic:** simulation asset capacities and profiles, events, weather/occupancy proxies and failure injections where measurement is absent.

Existing permitted third-party BMS telemetry may be useful to illustrate meter or equipment trends if the signal, units and ownership are verified and the relevant party authorises use. Hospital HVAC data is not a measured five-tower residential dataset. Do not present it as campus ground truth or publish confidential raw data. If it is unsuitable, use a documented synthetic sample for development, then seek permitted representative data for calibration.

### Illustrative long-format telemetry

The following are example schema rows only, not observations or actual readings from the campus.

| timestamp_utc | tower_id | asset_id | point | value | unit | quality | source |
| --- | --- | --- | --- | ---: | --- | --- | --- |
| 2027-01-06T09:00:00Z | A | A-MTR-01 | active_power | 18.0 | kW | GOOD | synthetic |
| 2027-01-06T09:00:00Z | C | C-FAN-01 | run_feedback | 1 | bool | GOOD | synthetic |
| 2027-01-06T09:01:00Z | C | C-MTR-01 | active_power | — | kW | STALE | synthetic |

A real dataset manifest should contain provenance/owner, time range, timezone, sampling interval, tags, unit mappings, permission/retention restrictions, transformations, missing-value rates, split boundaries and version or checksum. Invalid or stale readings remain flagged through model input, UI decisions and KPI computation.

Maintain an assumption register containing parameter name, units, value/range, model or asset reference, evidence category, source, rationale/uncertainty, reviewer and verification action. Keep public examples free of private site details, credentials, raw proprietary records and resident identifiers.

## 10. Evaluation and KPIs

### Reproducible comparison protocol

- Freeze scenario ID, weather/occupancy input, asset configuration, constraints, initial state, simulated time window, random seed and software/model versions.
- Run conventional and intelligent strategies from the same starting conditions. Preserve the same local protection model and independent constraints; repeat with several documented profiles/seeds or disturbances.
- Save raw telemetry, scenario events, forecast results, command/feedback and audit records separately for each run. Compute KPIs from logs with a script independent of the UI.
- Reconcile at least one energy and one service KPI manually against a short trace. Report missing data, uncertainty, unsuccessful scenarios and any constraint violations. No numerical improvement target is committed before establishing a baseline.

### Proposed primary scorecard

These are proposed metrics, not results. The team may finalise the 5–8 KPI set after verifying available data and the organiser's expectations.

| KPI | Calculation / unit | Data and comparison | Guardrail |
| --- | --- | --- | --- |
| Common-service energy | Σ valid P(kW) × Δt(h), kWh | Matched tower/campus meter interval; same scenario under both strategies | Same required service and measurement boundary |
| Peak campus demand | max P_campus over the defined measurement interval, kW | Same time step/aggregation and horizon; include recovery case | Report service availability alongside peak |
| Required-service compliance | Time meeting defined service conditions / required-service time × 100, % | Zone schedule and valid air-quality/illumination proxy or service state | Use documented approved/assumed thresholds; invalid data is not compliance |
| Priority-service restoration time | Time of last required eligible service confirmed restored − supply return, min | Power-restored event and valid running/available feedback | Report not restored if any defined priority service fails |
| Forecast error (MAE) | Mean of absolute actual − predicted demand, kW | Chronological held-out data; ML versus persistence/profile baseline | Same horizon and test samples, no leakage |
| Anomaly false-positive rate | False positives / all labelled normal evaluation windows × 100, % | Known/injected events and rule-vs-model comparison | Also report missed events, detection delay/lead time when possible |
| Critical alarm acknowledgement time | Acknowledgement timestamp − alarm timestamp, min | Event log; test cases under equivalent operator demo protocol | Never suppress alarms to improve KPI |
| Local constraint violations | Count of executed actions violating configured operating limits, count | Local-controller validation and state logs | No unsafe execution; report rejected requests separately |

Supplementary evidence: common-area lighting runtime (h/day), after-hours non-essential kWh, asset availability, advisory precision/recall, detection delay, override frequency, nuisance alarm ratio and engineering-model error (predicted versus measured kWh where comparable). Keep a definition, unit, timestamp window, baseline, source, verification method and guardrail for each metric actually reported.

Use **TBD / not measured** until a trace exists. Distinguish results from simulation, sample replay and field measurements; do not present a modelled saving as verified site savings.

## 11. Cybersecurity and safety

Design the architecture around least privilege, separation of supervision from local control and independently protected services. For the classroom prototype, the trust boundaries are logical; a field implementation would need an authorised network/security design and testing.

```mermaid
flowchart TB
    subgraph OT["Zone 1 — BA / OT local network"]
        F["Field devices & meters"]
        L["Local controllers and independent protections"]
        F <-->|Local authorised I/O| L
    end
    subgraph DMZ["Zone 2 — Integration boundary"]
        G["Gateway / API policy enforcement"]
        Q["Validation, logs, quality + command expiry"]
        G --- Q
    end
    subgraph SUP["Zone 3 — Supervisory network"]
        B["BMS telemetry / STRATUM services"]
        K["Audit logs and versioned backups"]
        B --> K
    end
    subgraph USERS["Zone 4 — Operator / IT access"]
        O["Authorised operator / technician"]
        V["Read-only viewer"]
        R["Approved remote access via MFA / VPN or jump host"]
    end
    L -->|Allowlisted telemetry + feedback| G
    G -->|Validated, allowlisted commands only| L
    G --> B
    B -->|Authorised request| G
    O <-->|Role-scoped authenticated session| B
    B -->|Read-only dashboards| V
    R -->|Approved, logged access only| B
```

There is no direct internet-to-controller path. Remote access is a proposed design path for a possible deployment; the simulation should operate offline without exposing OT endpoints.

### Threats and mitigations

| Risk | Required design response |
| --- | --- |
| Missing, stale, corrupted or spoofed measurement | Quality/age checks, source authentication where feasible, range plausibility, inhibit affected new supervisory actions and alert |
| Unauthorised command or privilege escalation | Role-scoped permissions, allowlisted writable points, command validation, approval and audit trail |
| Loss of network or supervisory service | Continue safe approved local sequences; show degraded mode, block unvalidated new starts/changes |
| Replay or delayed command | Request IDs, expiry, duplicate detection, current-state checks and feedback confirmation |
| Loss of configuration or model state | Versioned configurations, backups and tested restoration; verify integrity and equipment state before resuming automation |

Define an asset/account inventory, who can view/acknowledge/approve/override and which service identity may request only allowlisted changes. Log actor, request, timestamp, result and reason. Do not store secrets in the repository; use dependency/version tracking and synthetic data in public examples.

### Control authority

- **Advisory:** forecasts, anomaly alerts, maintenance recommendations and proposed restoration/optimization decisions.
- **Approval-based or bounded automatic:** simulated changes to eligible lighting/ventilation schedules and staging only inside approved local limits. Operator can reject, defer or select local/manual mode.
- **Prohibited:** bypassing equipment protection, energising/de-energising real field equipment, overriding fire/life-safety or lift protection, changing actual network/controller settings, or accessing restricted areas/data without authorisation.

For the failure test, simulate loss of meter/network data, confirm safe local operation and held supervisory requests, restore valid data/configuration, reconcile the equipment state and verify the controller can resume the permitted mode. Record the evidence. Independent protection must remain effective regardless of STRATUM's availability.

## 12. Honeywell challenge alignment

The official challenge guide's Section 13.1 is the central digital-technology acceptance basis for the BA team. The following is a project-specific interpretation of its five application areas and minimum demonstration package, not a claim of certification or completion.

| Guide §13.1 application | STRATUM implementation direction | Required proof to collect |
| --- | --- | --- |
| AI / ML equipment anomaly and failure-risk detection | Health detects abnormal fan behaviour and creates inspection advisory | Compare model and rule against labelled events; show false alarms and lead time/detection delay; technician review |
| AI / forecasting of occupancy and common load | Energy predicts common-load demand; Control uses output for bounded scheduling | Historical or clearly labelled sample back-test, actual ML result versus baseline, forecast errors/exceptions, proposed action and override tracking |
| Digital science / digital twin | Twin represents one tower's simplified equipment/energy model, repeated campus-wide | Document equations, parameters and assumptions; compare with measured data where available; predicted-versus-observed error and constraint results |
| Analytics / alarm rationalisation | Health, Resilience and Command show event timeline, correlated alarms, operator acknowledgement and maintenance priorities | Explain correlation logic, preserve original priority, report alarm/acknowledgement evidence |
| Cybersecurity / secure BA/OT | Logical zones, permitted flows, segmented access, local fallback, recovery | Threat and trust-boundary diagrams, permissions/asset inventory, logs, backup/restore plan and failure/recovery test |

### Wider challenge deliverables

| Official guide area | Project evidence to prepare |
| --- | --- |
| §2–4 · design basis, current practices and BA architecture | One-tower current-state workflow, campus boundary and equipment mapping; explain what is assumed versus observed; layered architecture and plain-language control sequence |
| §4.4 · BA deliverables | Alarm priority/escalation example, KPI baseline and verification plan, one-tower pilot and five-tower roadmap, architecture poster and presentation |
| §6 · selected KPIs | Define and compute a personally verifiable scorecard with units, sources, baseline, limits and method |
| §8 · evaluation rubric | Map site understanding, engineering quality, protection, data, reliability, efficiency, feasibility and teamwork to tangible evidence |
| §10 · BA presentation | Show current-state evidence, architecture, use-case prioritisation, sequence, safety, cybersecurity, results and scale-up; adapt to organiser-confirmed time |
| §13.1 / §13.3 · digital demonstration | Traceable dataset, engineering comparator, analytical visual and decision, uncertainty, abnormal test, human authority, cyber boundary and validated action |
| §14 · final go/no-go | Check normal/abnormal operation, model validation, safe state, pilot acceptance and evidence; mark incomplete items honestly |

Include the guide's required presentation slide titled **“AI, Digital Science, Analytics and Cybersecurity Demonstration”**, showing the complete data-to-action decision chain, failure handling and human decision point. The 6 January faculty showcase is intended to include an interactive simulation rather than a presentation-only submission; confirm final event format and timing with organisers.

### Evaluation rubric priorities

The supplied guide assigns 100 points across current-state understanding (15), engineering quality (20), safety/protection (15), data/KPIs (15), reliability/maintainability (10), energy/water value (10), feasibility/roadmap (10), and communication/teamwork (5). The build should produce direct evidence for each. In particular, a site map and model assumptions are as important as AI output, and safe local control cannot be replaced by dashboard polish.

## 13. Development roadmap and acceptance checklist

### Milestones

| Milestone | Goal | Planned exit condition |
| --- | --- | --- |
| M1 · Twin and baseline (before 6 January) | Usable simulation environment | One representative tower, five-tower view, same-scenario baseline runs, exportable telemetry and documented model assumptions |
| M2 · Faculty demonstration (6 January 2027) | Interactive engineering proof | Normal operation and initial rule-based comparison; anomaly/failure/recovery demonstration with visible operator decision, fallback, measured simulation KPIs and honest gaps |
| M3 · Analytics integration | Genuine analytical capability | Forecast model with chronological held-out error, equipment anomaly comparison and maintenance advisory, explainable decisions linked to data |
| M4 · Validation, resilience and cyber | Robust evidence rather than best-case demo | Repeated comparisons, failure suite, trust boundaries, role permissions, recovery tests and independently calculated KPIs |
| M5 · Final showcase / pilot plan | Challenge-ready package | Integrated demonstrator, checked acceptance evidence, poster/presentation, one-tower pilot plan, five-tower roadmap and offline fallback rehearsal |

The later showcase timeline and individual task owners should be confirmed by the team. The immediate goal is a repeatable simulation, not completion of every final feature by the first showcase.

### Project acceptance checklist

- [ ]  Repeatable conventional-versus-intelligent comparison
- [ ]  Actual ML forecasting output with error metric
- [ ]  Equipment anomaly detection and maintenance advisory
- [ ]  At least one abnormal-operation/failure test
- [ ]  Operator approval, override and local fallback
- [ ]  Cybersecurity trust-boundary diagram
- [ ]  Traceable dataset, assumptions and calculated KPIs

**Checking policy:** mark a box only when a reproducible implementation and its evidence exist. Diagrams and procedures in this planning README are proposed designs; they do not satisfy an implementation or tested-architecture acceptance criterion by themselves.

| Checklist item | Minimum evidence before checking |
| --- | --- |
| Comparison | Same inputs/conditions, both strategies, run logs, KPI script and result summary; a teammate can replay it |
| ML forecast | Actual trained/evaluated model, held-out predictions, error and baseline comparison, model/data version and limitations |
| Anomaly and advisory | Model or method versus rule, known event, score/alert, inspection recommendation, false-alert evidence |
| Abnormal test | Recorded scenario with fault injection, expected safe behaviour, observed response and pass/fail |
| Human authority and fallback | Pending approval → approve/defer → validation/feedback; manual/local mode and rejected unsafe request or safe fallback demonstrated |
| Cyber architecture | Final system-specific trust boundary, permitted data flows, roles, risks and recovery test/plan (not merely a proposed diagram) |
| Traceability and KPIs | Dataset manifest, assumption register, scenario/config IDs, reproducible calculations, baseline and valid units/guardrails |

## 14. Repository structure and collaboration

The proposed tree below is a guide for the first implementation, **not a claim these directories already contain code**. Prefer a small runnable repository with clear ownership over premature microservices. Amend the structure once the simulation engine and integration contracts are selected.

```text
stratum/
├── README.md
├── docs/
│   ├── assets/
│   │   └── stratum-platform.webp
│   ├── architecture/       # System & cyber boundaries, interface decisions
│   ├── engineering/        # Current-state map, assumptions, model equations
│   └── evidence/           # Sanitised test/KPI summaries and challenge traceability
├── simulation/             # Stratum Twin: engine adapters and asset/plant models
├── scenarios/              # Versioned scenario definitions (normal + failure)
├── config/                 # Tower/asset configurations, units and constraints
├── energy/                 # Forecasting, baselines, optimisation proposals
├── health/                 # Anomaly baseline/model, event and advisory logic
├── control/                # Supervisory policies, approval/command contracts
├── resilience/             # Fault injection, freshness checks, fallback/recovery
├── command/                # Operator UI and reporting
├── data/
│   └── sample/             # Small, synthetic or explicitly permitted sample data
├── evaluation/             # Reproducible KPI calculations and run comparisons
├── tests/                  # Unit, integration, scenario and failure tests
└── scripts/                # Setup, run, reset, export and demo utilities
```

### Initial workstreams (assign names at the team kickoff)

| Workstream | Immediate responsibilities | Handoff |
| --- | --- | --- |
| Twin / simulation | Evaluate the candidate engine, design representative tower equipment and five-tower aggregate, implement state and scenario contracts | Reproducible telemetry, configuration, model/assumptions, scenario runner |
| Data / ML | Inspect permitted data and tag/unit mappings; establish profile baselines and model evaluation plan | Public-safe sample schema, data manifest, forecast/anomaly artifacts and validation results |
| Control / resilience | Specify conventional and intelligent policies, local checks, approval workflow, stale data and restart sequences | Testable decisions, reason codes, correlation IDs and failure-test results |
| Command / integration | Build a restrained operator interface, campus/tower visibility, scenario controls and traceable scorecard | Integration with simulator and recorded demo; no independent fake state |
| Validation / documentation | Independently verify model equations and KPIs, maintain guide traceability, pilot and presentation evidence | Evidence-linked checklist and known limitations |

A person may own multiple workstreams; one integration owner should maintain the shared contracts and demonstration run. Teammates should be able to develop isolated modules with synthetic fixtures/replays without starting every component.

### Contribution workflow

- Keep `main` stable and demonstrable; use focused branches such as `feat/twin-baseline`, `feat/energy-forecast`, `feat/health-anomaly` and `test/stale-meter`.
- For each issue define the problem, input contract, expected output, test/acceptance condition and dependency. Keep pull requests small and reviewable.
- Never introduce a new unit, tag, time step, data-quality meaning or command format without coordinating the interface and documenting the change.
- Every feature should include a reproducible test, synthetic/permission-cleared sample input, expected outcome and failure behaviour. Log an engineering decision when the team changes a chosen engine, model or operating policy.
- Keep a `docs/evidence/` index linking scenario IDs, configuration versions, logs or sanitised summaries, chart/metric outputs and checklist items. Use run IDs and commits to identify what was tested.
- Do not commit secrets, personally identifiable data, private client/site documents, large raw datasets, trained weights without permission or fabricated results. Add appropriate ignore rules and an example environment configuration when code is added.
- As soon as a working simulation exists, document the actual installation, engine/dependency versions, environment requirements, run/reset/export commands, configuration and UI access here. Until then, there are no supported install or execution commands.

### First integration sequence

1. Agree on the system boundary, asset tags, time model, data contract and scenario IDs.
2. Select and test the simulation approach on one equipment zone; build one detailed tower.
3. Replicate the configurable tower model five times; verify aggregation and units.
4. Implement the same local checks for the conventional and provisional intelligent supervisory strategies.
5. Add scenario injection, operator actions and command/feedback logging.
6. Expose a simple command view and compute results from logs independently.
7. Bring in actual forecasting and anomaly models through the agreed interfaces, validate both normal and abnormal scenarios, then update the checklist and README with evidence.

## 15. Pilot and scale-up

A real campus pilot is a proposed engineering activity, not part of the student's permission to control actual equipment.

1. **Survey:** obtain authorised equipment/current-state mapping, operating requirements, points, existing schedules, permissions and safety boundaries for one tower.
2. **Read-only shadow mode:** integrate approved points, observe representative operations, compare model output against measured data and quantify false alarms, missing data and recommendation quality without issuing commands.
3. **Approved limited pilot:** after facility engineering review, retain the existing controller protection; test only a narrow eligible schedule or staging change under operator supervision with rollback and documented acceptance criteria.
4. **Verify / go-no-go:** compare against an established site baseline and agreed service/energy limits; independently review safety, data quality, false alerts, local fallback and recovery. Stop or redesign if protections, required service, cybersecurity or data quality fail acceptance.
5. **Standardise and expand:** reproduce tag maps, permission models, documented configuration and verification on additional towers; validate campus aggregation and shared services before enabling coordinated operation across all five.

The operational goal is to reduce avoidable service energy and improve response visibility, not to maximise a savings percentage at the expense of resident comfort, safety or availability.

## 16. References and limitations

- *Future-Ready High-Rise Campus — Four-Group Engineering Challenge*, supplied Honeywell challenge guide, file `High_Rise_Campus_BA_PA_Student_Challenge_v0.docx`: §§2–4 (campus basis and BA scope), §6 (KPIs), §8 (rubric), §10 (BA presentation), §13.1 and §13.3 (digital demonstration and evidence), §14 (final checklist).
- Team's earlier Campus Power Recovery brief (26 December 2026): informs the abnormal service-restoration scenario; superseded as the **primary** problem by the broader intelligent building-service management scope.
- Existing permitted BMS telemetry and representative site evidence, if approved and verified: candidate inputs only, not yet incorporated or calibrated.
- Candidate simulation technologies: EnergyPlus, OpenStudio, BOPTEST and URBANopt. Selection, versions and verified integration details will be recorded during M1.

**Current limitations:** No simulation, measured site baseline, trained forecasting/anomaly model, verification run, production cybersecurity implementation or field integration has been completed in this repository at the time of this planning brief. Simulator choice, equipment specifications, data permissions, thresholds, time step, team ownership and later milestone dates require confirmation. No reduction in kWh, peak kW, failure rate or service-restoration time is claimed before evidence exists.

---

**STRATUM** · Observe → understand → recommend → authorise → verify.
