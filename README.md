# Counter-Phased Seat Shuttle and Capture Keel for Rest-and-Stride Leg-Wheel Stair Chairs

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Legged Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=legged-robotics)

---

### Why We Invented This Technology
Roughly 80 million people need a wheelchair (WHO estimate), and a single flight of stairs or a kerb can cut them off from homes, schools, clinics and jobs; in most low-income housing there is no lift and no prospect of one, so people are carried by relatives or stay indoors. Passenger-carrying legged or leg-wheel chairs were long impractical because walking machines burned too much energy and could not be trusted on real stairs. Two 2026 results change that: the RAIBO2 quadruped (Nature, September 2026) ran a full marathon on one charge with a cost of transport of 0.25, below the human figure of 0.37, using a reinforcement-learned policy, and reinforcement-learned controllers achieved continuous blind climbing of 20 cm stairs on a wheel-legged biped (CTBC, arXiv, February 2026). Yet a February 2026 review of stair-climbing wheelchairs (ChemRxiv preprint, not yet peer reviewed) says legged-wheelchair designs still chase single metrics while neglecting energy use and rider comfort, and the transformable quadruped wheelchair work I found was validated only in simulation; if nothing changes, these efficiency gains will stay in inspection and research robots and the stair barrier will remain.

### The Innovation
## Abstract
A leg-wheel mobility chair is disclosed whose chassis climbs stairs intermittently while its rider travels at constant velocity. Between strides, a lugged ventral keel rests on the stair nosings. Four backdrivable wheel-legs then lift the chassis no more than 25 mm and carry it one stair pitch. A seat shuttle on a rail parallel to the keel moves in counter-phase, cancelling the stop-go motion so the rider feels an escalator-like straight line. Because the keel never leaves a 25 mm band above the nosings, an actuator or power fault ends in a passive, lug-locked rest. Legs bear load for about 20 s per flight (estimate), which permits commodity hub motors and a sub-1 kWh battery.

## Background & Prior Work
Commercial stair-climbing chairs use balancing wheel clusters (DEKA iBOT) or rubber tracks (Scewo BRO, TopChair-S). They are heavy and costly, and tracked types pivot abruptly at the top landing. Alternating-support climbers are old: US 3,142,351 (1962) moves grippers on a reciprocating walking beam parallel to the stair slope, and the background of US 9,445,960 describes a chair whose skids rest on step noses at intervals. Learned legged chairs exist mainly as simulation studies, notably the Transformable Quadruped Wheelchair (Akamisaka et al., 2024–2026), a Unitree-B2-style design trained in Unity.

Free-standing legged chairs must hold a rider on continuously torqued joints. The losses and the fault consequences are severe. This disclosure keeps the alternating-support principle but adds three things the retrieved art does not show: a counter-phased seat shuttle, a capture-band invariant for backdrivable legs, and use of the keel as a measurement datum.

## Competitive Landscape & Strategic Edge
DEKA/Mobius, Scewo and TopChair sell certified chairs at prices far above ordinary power chairs. Unitree, Swiss-Mile and similar wheel-leg platforms carry payloads but treat trunk contact as failure. Toyota and Kawasaki have shown rideable legged concepts. The blind spot is shared: every legged design assumes a floating base, so safety must come from redundant sensing and oversized actuators. Stair-chair makers, for their part, assume the seat is rigid to the climbing mechanism, so intermittent mechanisms feel jerky and were abandoned for tracks. Inverting both assumptions makes body contact the designed rest state and the seat a moving stage. Safety then comes from geometry and comfort from kinematics, which opens the design to commodity hoverboard-class motors.

## Core Concept
**Architecture.** The chassis carries four subsystems.
- **Keel:** two 6061 aluminium rails, 1.05 m long and 0.32 m apart, mounted through four load cells. Each is faced with transverse polyurethane lugs (80–90 Shore A, 12 mm deep, 30 mm pitch, downhill face square, uphill face ramped about 30°).
- **Wheel-legs:** four two-joint legs (hip pitch and knee, links about 0.30 m) outboard of the keel, track width ≤0.62 m. Each joint is a 350 W-class hub motor through an 8:1 belt stage with field-oriented drive. Each foot is a braked hub-motor wheel.
- **Seat shuttle:** a linear rail parallel to the keel with 150 mm travel, driven by a 10 mm-lead ball screw, a 400 W servo and a spring-applied brake.
- **Seat leveller:** a pivot on the shuttle carriage set by a self-locking linear actuator (0–40°).

In rolling mode the legs fold onto elastomer hard stops, so joint motors are de-energised and the chair is an ordinary four-wheel-drive power chair.

**Rest-and-stride cycle.** During rest (T_r ≈ 0.6 s) the keel bears on at least two nosings, and the unloaded legs move their wheels to the next treads and brake. During the stride (T_s ≈ 1.2 s) all four legs load together.
- They raise the chassis normal to the stair line by z(t) = h·sin²(πt/T_s), with h = 20–25 mm.
- They translate it one pitch p = √(r² + g²) along the stair line on a minimum-jerk profile x_c(t) = p(10s³ − 15s⁴ + 6s⁵), s = t/T_s.
- Touchdown normal velocity is zero by construction.

No three-leg stance occurs on stairs, so no leg carries more than about 0.35 of gross weight (about 630 N at 185 kg gross, estimate). Descent runs the cycle in reverse and regenerates.

**Counter-phased shuttle.** The rider's commanded speed is v = p/(T_r + T_s), which is 0.18 m/s and about 1.8 s per step at p = 0.33 m. The shuttle position relative to the chassis is x_s(t) = x_s0 + v·t − x_c(t).
- **Stroke:** p·T_r/(T_r + T_s), about 0.11–0.125 m.
- **Peak relative speed:** 1.875p/T_s − v, about 0.33 m/s.
- **Along-rail force:** m_r·g·sinθ ≤ 665 N for a 110 kg rider at 38°.
- **Peak shuttle power:** about 220 W, regenerative during the stride.

The rider's along-slope acceleration is nominally zero. The only residual is the normal heave, with peak 2π²h/T_s² of about 0.27–0.34 m/s². The experience target is the escalator: a familiar, constant-velocity, straight-line ride with a level seat.

**Capture band.** On stairs the controller enforces one invariant: lug tips never exceed c_max = 25 mm from the nosing line.
- **Fault outcome:** loss of power, a drive, a sensor or traction produces a fall of at most 25 mm, then a slide of at most one lug pitch until a square lug face seats on a tread.
- **Energy absorbed:** about 80 J or less (estimate), taken by the lugs and seat cushion.
- **Holding:** a seated lug bears on a horizontal tread, so the reaction is vertical and does not depend on friction.
- **Shuttle:** its brake closes on power loss.
- **Unloading rule:** legs unload only when the load-cell centre of pressure lies at least 60 mm inside the span of loaded nosings.
- **Rider control:** a hold-to-run input; releasing it completes the current stride (≤1.2 s) and parks.

**Keel as datum and learned residual.** With the keel resting, chassis IMU pitch equals stair pitch θ. Each leg lowers its wheel until estimated contact force exceeds about 15 N, which gives tread height relative to the keel line. It then rolls forward until the wheel torque rises at the riser, which gives the going. Rise, going and pitch are therefore measured every step without cameras, and they schedule the stride and shuttle.

Control is a scripted stride reference plus a residual policy, a small MLP trained with PPO in Isaac Lab or MuJoCo.
- **Observations:** joint states, IMU, keel load cells, shuttle position.
- **Rates:** 50 Hz actions, 1 kHz joint PD.
- **Rewards:** reference tracking, a barrier penalty on clearance above c_max, touchdown velocity below 0.05 m/s, rider-frame acceleration, and Στ².
- **Termination:** keel contact is not a termination. Random actuator dropouts are injected, and each must end in a lug-seated rest.
- **Randomisation:** rider 40–110 kg, centre-of-mass offset ±80 mm, riser 140–200 mm, going 240–330 mm, nosing radius 0–15 mm, friction 0.3–1.0.

**Transitions and kerbs.** At entry the legs pitch the chassis to the probed θ and lay the keel on the first nosings while the seat levels. At the top the uphill wheels roll onto the landing and the legs carry the chassis for 3–5 s. Kerbs up to 200 mm use a static crawl with legs loaded for a few seconds. The keel-length rule is L ≥ h_c·tanθ_max + p_max + margin, where h_c is combined centre-of-mass height above the keel line. With h_c ≤ 0.50 m, θ_max = 38° and p_max = 0.37 m, this gives 0.76 m plus margin, hence 1.05 m.

## Physics & Logical Feasibility
**Static stability.** At rest, the gravity line must fall between loaded nosings. It meets the keel line h_c·tanθ ≤ 0.39 m downhill of the centre-of-mass foot. Placing that foot 0.90 m from the keel's downhill end leaves about 0.08 m margin after shuttle travel, and the load cells verify it before the legs unload.

**Energy.** Lifting 185 kg through a 3 m storey needs 5.4 kJ (1.5 Wh). Joint copper loss is Σ(τ/K_m)². With K_m of about 5.6–8 N·m/√W at the joint (estimate, to be measured) and torques of 40–76 N·m, stride loss is about 0.4–1 kW for about 19 s per 16-riser flight, or 2–5 Wh per storey.

**Daily budget (estimates):**
- 20 km rolling at 13–16 Wh/km (rolling coefficient 0.02, 80% drivetrain): 250–320 Wh.
- 20 storeys: ≤100 Wh.
- Electronics at 15 W for 14 h: 210 Wh.
- Total: about 0.6 kWh, within a 48 V, 20 Ah (960 Wh) pack.

**Comfort.** Heave r.m.s. stays below the 0.315 m/s² "not uncomfortable" guide in ISO 2631-1.

## Implementation Readiness & Key Constraints
**Roadmap, 12–18 months for a ballast-dummy prototype:**
1. Bench-test one leg for K_m, peak torque and thermal rise.
2. Build the keel and shuttle on a test stair and verify lug capture by dropping from 25 mm at 185 kg.
3. Train the residual policy in simulation.
4. Run integrated trials with an instrumented dummy, before any human riding.

**Prototype bill of materials (estimates):**
- 12 hub motors and six dual drives: about $2,000.
- Structure and machining: $1,500.
- Battery: $400.
- Shuttle, leveller, sensors and computer: $1,000.
- Belts, bearings, seat and sundries: $1,800.
- Total: under $7,000, within the $10,000 ceiling using free simulators.

**Constraints:** hub-motor torque density must be confirmed. Belt-stage stiffness limits tracking. Top-landing and entry transitions lack the full keel guarantee and need the most testing. Human trials need ethics approval and ISO 7176-28 style testing.

## Utility & Purpose
The chair addresses the fact that affordable powered chairs stop at stairs, while those that climb are costly, heavy, slow or need a helper. It targets users in walk-up housing, older buildings, transit stations with broken lifts, and low-income regions where kerbs and steps are everywhere. Benefits are independent stair and kerb access, an estimated flight time of about 30 s for 16 risers, a level and constant-velocity ride, a parked safe state never more than 1.2 s away, and full-day range. Caregivers gain from not having to lift. Open publication lets small workshops and assistive-technology non-profits build it.

## Potential Applications & Impact
The same mechanism suits stair-capable delivery carts, patient-transfer and evacuation chairs, and inspection robots carrying fragile payloads. In each, a constant-velocity payload over intermittent supports is valuable. For legged-robotics research, permitted and rewarded body contact with a guaranteed capture state offers a cheap safety argument for heavy payloads, and could let quasi-direct-drive legs be sized for bursts instead of holds. The keel-datum method gives camera-free stair metrology that works in darkness, smoke or glare. In the longer term, geometry-based safety cases could shorten the certification path for legged assistive devices and shift cost from redundancy electronics to simple structure.

## Market/Adoption Feasibility (If Applicable)
A production bill of materials of a few thousand dollars is plausible (estimate), because the parts are high-volume commodities: hoverboard motors, e-bike batteries, ball screws and aluminium extrusion. Barriers are medical-device regulation, liability, service networks, and user trust in a new gait. The chair is also about 1.05 m long, similar to existing power chairs, which limits tight landings. Adoption is helped by open simulation stacks, low-cost field-oriented drives, and a familiar escalator-like ride that eases onboarding. Reimbursement systems that already fund power chairs could absorb a device in this price class more readily than current stair climbers.

## Risk & Counterarguments
- **Nosing engagement:** lug capture may weaken on rounded, carpeted, worn or open-riser stairs. Engagement must be characterised and such stairs refused by the probing routine.
- **Stair damage:** point loads could harm fragile nosings.
- **Stair geometry:** winders and spiral stairs are outside the primary embodiment.
- **Transitions:** top-landing and entry phases rely on loaded backdrivable legs for seconds, and this is the residual fall hazard.
- **Shuttle faults:** a tracking error or brake failure would degrade comfort or shift the centre of mass.
- **Sim-to-real gap:** belt compliance may not transfer.
- **Prior art:** a sceptic may argue this is an old walking-beam idea with servos. The distinguishing elements are stated explicitly below.
- **Regulation:** approval and insurance for rider-carrying robots remain demanding.

## Open Questions & Future Research Directions
- Measured lug holding capacity versus nosing radius, material and contamination.
- Optimal lug geometry and replaceable facings.
- Whether riders prefer facing uphill in both directions.
- Rider-adaptive cadence and stride smoothing.
- Adding hip abduction for winders and spiral stairs.
- A folding keel tail for shorter wheelbase.
- Clutched parallel springs to cut stride losses.
- Extending the capture invariant to landing transitions with auxiliary skids.
- Formal verification of the centre-of-pressure unloading rule.
- Long-term wear and acoustic comfort.
- Clinical usability studies with diverse users, including pressure-care seating integration.

## Novelty Threshold Justification
**Medium Novelty.** The closest art is the alternating-support stair chair: the walking beam of [US 3,142,351](https://patents.google.com/patent/US3142351A/en) and the skids resting on step noses described in the background of [US 9,445,960](https://patents.google.com/patent/US9445960). Next closest is the RL-trained [Transformable Quadruped Wheelchair](https://www.researchgate.net/publication/381251885_Transformable_Quadruped_Wheelchairs_Capable_of_Autonomous_Stair_Ascent_and_Descent). Intermittent support itself is therefore not claimed. What the searches did not surface is:
1. a seat shuttle counter-phased to an intermittent chassis so that the rider's velocity is constant;
2. a bounded hover-band invariant that makes a lugged keel the passive capture state for backdrivable learned legs, with load-cell-gated unloading;
3. keel-referenced proprioceptive stair gauging.

Full patent texts were not reviewed, only search summaries.

## References & Prior Art Checks
- [US 3,142,351, Stair climbing wheelchair](https://patents.google.com/patent/US3142351A/en)
- [US 4,108,449, Stair-climbing wheelchair](https://patents.google.com/patent/US4108449A/en)
- [US 9,445,960 B2, Stair-climbing wheelchair](https://patents.google.com/patent/US9445960)
- [Transformable Quadruped Wheelchairs Capable of Autonomous Stair Ascent and Descent (2024)](https://www.researchgate.net/publication/381251885_Transformable_Quadruped_Wheelchairs_Capable_of_Autonomous_Stair_Ascent_and_Descent)
- [Akamisaka et al., walking and wheel movement via RL (2025)](https://www.researchgate.net/publication/391680169_Acquisition_and_Evaluation_of_Walking_and_Wheel_Movement_for_a_Transformable_Quadruped_Wheelchair_Using_Reinforcement_Learning)
- [Stair-climbing wheelchairs review](https://www.researchgate.net/publication/401086588_Stair-climbing_wheelchairs_for_enhanced_mobility_A_comprehensive_review_of_design_concepts_mechanisms_and_performance)
- [Barrier-based style rewards, arXiv 2409.15780](https://arxiv.org/pdf/2409.15780)
- From recall: DEKA iBOT; Scewo BRO; TopChair-S; Lee et al., Science Robotics 2024 (wheeled-legged locomotion); ISO 2631-1; ISO 7176-28.

**Prior art searched:**
1. Query: `stair-climbing wheelchair skid rails rest on stair nosings while legs reposition, intermittent lift-and-shift "walking beam" patent`. Used US 3,142,351, US 4,108,449 and US 9,445,960.
2. Query: `rideable wheel-legged quadruped wheelchair stairs reinforcement learning person-carrying legged chair 2025 2026`. Used the Transformable Quadruped Wheelchair papers and the review.
3. Query: `quadruped robot belly body contact support stairs resting chassis on step edges gait "body contact" learned locomotion sliding seat constant velocity compensation`. Found no deliberate keel-rest or seat-shuttle result; used arXiv 2409.15780 as context.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/counter-phased-seat-shuttle-and-capture-keel-for-rest-and-stride-leg-wheel-stair-chairs)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-counter-phased-seat-shuttle-and-capture-keel-for-rest-and-stride-leg-wheel-stair-chairs)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-counter-phased-seat-shuttle-and-capture-keel-for-rest-and-stride-leg-wheel-stair-chairs)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Counter-Phased-Seat-Shuttle-and-Capture-Keel-for-Rest-and-Stride-Leg-Wheel-Stair-Chairs.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Counter-Phased-Seat-Shuttle-and-Capture-Keel-for-Rest-and-Stride-Leg-W.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Counter-Phased-Seat-Shuttle-and-Capture-Keel-for-Rest-and-Stride-Leg.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/uhqblSnl9Jy8VHA_2qVRWzklY4crwi-tMFpJq0jnGcM)
- [View Implementation Guide on Arweave](https://arweave.net/Srw6vvZASyvvhV3B9m5zCTF8IAOH2i7lGNmj9XekL8o)

**Suggested Citation:**
> Unpatentable.org (2026). *Counter-Phased Seat Shuttle and Capture Keel for Rest-and-Stride Leg-Wheel Stair Chairs.* Defensive Publication Series.
> https://unpatentable.org/innovation/counter-phased-seat-shuttle-and-capture-keel-for-rest-and-stride-leg-wheel-stair-chairs

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Legged Robotics",
  "published": "2026-12-12",
  "arweave_main_tx": "uhqblSnl9Jy8VHA_2qVRWzklY4crwi-tMFpJq0jnGcM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Srw6vvZASyvvhV3B9m5zCTF8IAOH2i7lGNmj9XekL8o",
  "value_unlocked": "$43B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
