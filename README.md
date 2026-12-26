# Lockable Tuned Mass Damper as a Self-Calibrating Wear Gauge for 4 K Cryocooler Cold Heads

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Quantum Computing Hardware](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=quantum-computing-hardware)

---

### Why We Invented This Technology
People with suspected stroke, brain tumour, spinal cord compression or complicated epilepsy lose a diagnosis when the only MRI in reach is down. In a 2022 survey of sub-Saharan African centres, 83 of 110 scanners were working, so about 25% were not. If those 27 idle scanners would each do 2,000-3,000 scans a year (my assumption), that is roughly 54,000-81,000 missed scans a year in the surveyed group alone, with some patients facing delayed treatment, long travel or avoidable disability. The survey does not say how many failures were cryogenic, and about 40% of units were below 1 T, many of which may not use helium-cooled magnets, so this problem covers only a share of that downtime. The enclosure is a mix of patents on recondensing magnets and cold-head service, proprietary parts and locked service data. Early cryocooler patents have probably expired, so an open alternative looks feasible. The same class of 4 K cryocooler also pre-cools many quantum computers, so an open answer would serve both fields. If nothing changes, hospitals keep facing costly cold-head swaps, helium refills and long outages they cannot predict or fix locally.

### The Innovation
## Abstract
A tuned mass damper on the cold-head flange usually only quiets vibration. Here it also measures. Locking and releasing its moving mass gives two known mechanical loads. Accelerometers on the flange and moving mass then yield the cold head's internal "blocked force", largely independent of the cryostat beneath it. The only calibration standards are a weighed brass block and gravity. Because the result belongs to the cold head and not the site, hospitals and repair workshops can pool readings, spot decline early and verify local rebuilds. A battery inverter carries cooling through outages, and its monthly test varies compressor pressure to separate gas forces from mechanical wear forces.

## Background & Prior Work
Heater duty already indicates cooling margin in zero-boil-off magnets: [US 7,515,973](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7515973) describes a 10% duty alarm giving roughly a month's warning. [EP2326893B1](https://patents.google.com/patent/EP2326893B1/en) compares a cryocooler's vibration with a stored health fingerprint, and a [2017 paper](https://pdfs.semanticscholar.org/bdd7/fb89ee544e866132762156722ea0e0b6739b.pdf) fitted add-on vibration sensors to MRI cold heads. [US4862697A](https://patents.google.com/patent/US4862697A/en) places a tunable weighted cantilever on a cryopump drive.

Raw vibration, however, mixes the cold head with its mount, so one site's fingerprint does not transfer to another. In-situ blocked-force methods (ISO 20270) remove the mount but normally need separate excitation. This concept uses the damper itself as a switchable, self-weighing load, so the running cold head supplies the only excitation.

## Competitive Landscape & Strategic Edge
MRI manufacturers monitor magnets remotely, cryocooler makers sell exchange cold heads, and independent service firms offer refurbishment. Monitoring vendors sell vibration trending, but each installation must learn its own baseline. The blind spot is comparability: a small hospital with one scanner may never see enough failures to learn from them, and a rebuilt cold head has no portable proof of condition. A mount-independent force signature addresses both. It lets sites share meaningful data without scanner software access or patient information, and lets a workshop bench result be checked after installation. The damper also reduces vibration, giving owners an immediate reason to fit it before any fleet database exists.

## Core Concept
**Hardware.** The primary embodiment suits Gifford-McMahon (GM) cold heads running at 1.0 Hz on 50 Hz mains or 1.2 Hz on 60 Hz mains. Two 2.00 kg brass masses sit symmetrically about the displacer axis on a split aluminium collar clamped to the room-temperature flange (total moving mass m_d = 4.00 kg). Each mass rides on four phosphor-bronze leaves, 1.0 mm × 25 mm × about 62 mm free length, behaving as fixed-guided beams. Combined stiffness is about 91 kN/m, giving f_d ≈ 24 Hz; moving the leaf clamps trims this. Constrained viscoelastic layers provide damping, with no sliding joints. Tapered brass pins lock the masses, and the locked assembly must resonate above 180 Hz. All parts are non-ferromagnetic and tethered. DC-coupled MEMS accelerometers (about 25 µg/√Hz) sit on the collar and each mass, sharing one clock; the two mass signals are averaged.

**Tuning.** A survey finds the strongest flange mode f_s between 15 and 50 Hz. For an assumed effective modal mass of 80 kg, the mass ratio is μ = 0.05. Den Hartog tuning gives f_d = f_s/(1+μ) and damping ratio √[3μ/8(1+μ)³] ≈ 0.13. Predicted peak amplification falls from about 25 (at 2% structural damping) to about √(1+2/μ) = 6.4. Diagnosis does not depend on these values holding, because damper force is measured directly as mass times acceleration.

**Two-state measurement.** With the cold head running continuously, record 10 minutes locked (L), 10 free (F), then repeat both. The drive motor is synchronous, with 50 mains cycles per displacer cycle, so mains phase supplies the angular reference; variable-speed drives need a shaft pulse. Synchronous averaging extracts a complex acceleration at each multiple n of displacer frequency. If a is flange acceleration, a_d is moving-mass acceleration and M_s is the apparent mass of the coupled cold head and mount:

- F_b = M_s·a_L + m_d·a_dL = M_s·a_F + m_d·a_dF
- **F_b = m_d(a_dL·a_F − a_dF·a_L)/(a_F − a_L)**
- M_s = m_d(a_dF − a_dL)/(a_L − a_F)

F_b is the force that would hold the flange still. With the flange held, the mount cannot influence it. The flange sensor's gain cancels from F_b. The mass sensor is calibrated by turning it over in gravity (±1 g), and m_d comes from a scale. In the locked state a_dL must equal a_L, which checks the lock and the sensor match.

**Validity gate.** Accept only orders where |a_F − a_L|/|a_F| ≥ 0.15. For the example values this holds over roughly 20–36 Hz, about 17 usable orders at 1.0 Hz or 14 at 1.2 Hz. If line readings repeat within 0.3%, worst-case force error at the gate is about √2 × 0.3%/0.15 ≈ 3%. Reject runs whose repeated pairs disagree by more than 5%. Between monthly lock tests, the released damper estimates daily F_b = M_s·a_F + m_d·a_dF. A changed M_s indicates an altered mount, not automatically a worn cold head.

**Separating gas force from wear.** The battery inverter powers the compressor, while a small separate sine inverter keeps cold-head speed fixed. During a monthly outage drill, the compressor runs for 10 minutes at each of three permitted frequencies, for example 50, 45 and 40 Hz. This varies supply-return pressure difference ΔP. Fit each order as **F_b,n = α_n·ΔP + β_n**. The α_n terms should track pressure timing, flow and seal leakage; the β_n terms should track inertia, impacts and bearing play. These fault assignments are hypotheses for teardown validation. Poor linearity voids the split but not F_b.

**Shared intelligence.** Each site publishes only model, hours, ΔP, F_b, α, β, cooling margin and later teardown findings. A hierarchical model learns the normal mean and unit-to-unit covariance for each cold-head model, giving a new site limits from its first test. An alert requires a multivariate deviation beyond the fleet's 99% limit in three consecutive weekly summaries, or a falling heater margin. The latter gives time remaining as (P_heater − P_min)/|dP_heater/dt|: a fall from 0.30 W towards 0.05 W at 0.02 W/week leaves 12.5 weeks. Heater margin remains essential because regenerator degradation may be mechanically silent.

**Outage and repair.** On power loss, the inverter restarts the compressor after its required pressure-equalisation delay. A 7.5 kW load for 4 hours needs 30 kWh delivered, or about 36 kWh nominal at 92% inverter efficiency and 90% depth of discharge. Backup water at 5.4 L/min with a 20 K rise removes the heat. On an alert, a technician schedules a displacer exchange using published drawings, seals, valve discs and bearings. Before shipment, a workshop bench records F_b at matched speed and ΔP; after installation the hospital repeats the test. Acceptance requires F_b within fleet limits, a leak-tight system and recovered cooling margin.

## Physics & Logical Feasibility
The damper creates no cooling and harvests no useful power; it redistributes vibration and measures force. The equations are linear force balances with two unknowns and two independent states. They assume steady operation, predominantly axial motion and weak mechanical coupling through cold-end contacts. Stiff cold straps or strong rocking invalidate the single-axis result, so transverse motion must be checked.

Ten-minute averaging reduces sensor noise to roughly 1 µg, so a 1 mg line is resolvable. A stopped cold head adds heat leak, so continuous battery operation is preferred to duty cycling. As a fallback scale, a 3 W load boils about 4 L of liquid helium per hour if vented. Low-helium sealed magnets have far less buffer and need prompt restart or approved ramp-down. Relief devices are never altered.

## Implementation Readiness & Key Constraints
All components exist commercially or can be made in an ordinary machine shop. Suggested stages, with estimated durations:

1. **Months 0–9:** test one cold head on three deliberately different mounts. Continue only if F_b agrees within 10% while raw acceleration does not.
2. **Months 9–24:** seed worn seals, valve discs and bearings on a bench, measuring 4 K capacity alongside F_b.
3. **Months 18–42:** instrument 30–50 MRI and laboratory systems, with teardown after each service.
4. **Months 36–54:** publish validated limits, rebuild manuals and drawings.

Estimated development cost is $5–8 million, below the $50 million ceiling. Dependencies include turret clearance, compressor tolerance of variable frequency, fringe-field sensor testing and qualified helium, electrical and magnet-safety staff. Where the compressor cannot be varied, two-state measurement still works without the α/β split.

## Utility & Purpose
The system answers three practical questions for local staff: is the cold head changing, will cooling survive this outage, and did the repair work? Immediate beneficiaries are hospitals far from vendor depots, independent service engineers, NMR facilities and laboratories running GM-cooled magnets. A technician performs a lock-release routine, reads a pass, watch or replace result, and orders an exchange displacer before cooling is lost. Planned replacement avoids the most expensive outcome, a warm magnet needing bulk helium and recommissioning. Shared teardown records also help sites with one machine benefit from failures observed elsewhere, without disclosing patient data or relying on vendor-only monitoring.

## Potential Applications & Impact
Beyond MRI, the method could serve GM-cooled cryopumps, helium recondensers and superconducting research magnets. Quantum computers commonly use pulse-tube coolers, which have no cold displacer. There, a secondary embodiment tuned near a flange mode could track rotary-valve and pressure-wave changes while reducing vibration, but requires its own fleet model and should not inherit GM fault labels.

The wider effect is a portable condition record for rotating and reciprocating machines. Any existing tuned damper with a measurable moving mass and a safe lock could become a force gauge, including those on compressors or pumps. For cryogenics, comparable open data could support independent parts qualification, reduce helium loss and make superconducting equipment more practical where vendor support is distant.

## Market/Adoption Feasibility (If Applicable)
These are planning estimates, not quotations. A damper and electronics kit might cost $1,000–2,000; a 36 kWh battery, inverter and water bypass, $12,000–20,000 installed. If a vendor swap with major refill costs $60,000–100,000, the target is $12,000–20,000 per event. A local event could total $9,000–16,000: refurbished displacer $4,000–7,000, labour $2,000–3,000, adsorber $1,000–2,000 and limited helium top-up $2,000–4,000. The one-fifth target therefore depends on intervening before major boil-off, and excludes the shared, multi-year battery investment. Regional exchange pools would spread workshop costs. Barriers include service contracts, warranty terms and compressor interlocks.

## Risk & Counterarguments
Wear may alter forces outside the usable band, or appear only after cooling declines; no lead time is claimed until seeded-fault and field trials establish one. Different faults may look alike, so alerts should trigger inspection, not automatic diagnosis. Lock looseness, rocking or hose movement can bias results. Work near a magnet carries projectile, asphyxiation, electrical and quench hazards, requiring trained staff and non-ferromagnetic tools. Opening a cold sleeve can admit air that freezes, so exchanges need documented helium purging. Medical-device modification rules and third-party patents need local review; publication does not grant freedom to operate. An optional pneumatic lock enables unattended tests but adds jamming risk; manual pins remain primary.

## Open Questions & Future Research Directions
Key questions are how strongly F_b varies among healthy units, how it shifts with seal wear, and whether α and β respond to different faults. Trials should measure cross-axis error and compare one-axis results with full ISO 20270 testing. A second damper near 40 Hz could widen the diagnostic band. Researchers should also test whether relative phase between α and β reveals valve-timing drift. Fleet models need methods for sparse failures, inconsistent teardown labels and unequal participation. Open seal materials, regenerator refurbishment and purge procedures deserve separate qualification, since good diagnosis cannot compensate for poor replacement parts.

## Novelty Threshold Justification
**Medium Novelty:** a cross-domain synthesis with a specific new mechanism. The closest art found is [EP2326893B1](https://patents.google.com/patent/EP2326893B1/en) for cryocooler vibration fingerprints, [US4862697A](https://patents.google.com/patent/US4862697A/en) for a tunable drive absorber, and [in-situ blocked-force work](https://pub.dega-akustik.de/DAGA_2010/data/articles/000516.pdf) using modified receivers. Two-load source characterisation is also known in acoustics. The new element is locking and releasing an instrumented tuned damper on an operating cold head, using its weighed mass as the force standard to solve blocked force and coupled apparent mass together. The pressure-varied outage drill and transferable rebuild acceptance test extend this. No retrieved result showed that combination, but the review used search excerpts, not full claims, and cannot prove absolute novelty.

## References & Prior Art Checks
- [US 7,515,973](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7515973), cooler modelling
- [EP2326893B1](https://patents.google.com/patent/EP2326893B1/en), cryocooler health
- [US4862697A](https://patents.google.com/patent/US4862697A/en), cryopump isolation
- [J. Sensor Technology 2017, 7, 39–51](https://pdfs.semanticscholar.org/bdd7/fb89ee544e866132762156722ea0e0b6739b.pdf)
- [DAGA 2010](https://pub.dega-akustik.de/DAGA_2010/data/articles/000516.pdf), structure-borne source characterisation
- ISO 20270:2019, indirect blocked-force measurement
- Den Hartog, *Mechanical Vibrations* (recall)

**Prior art searched:**
1. "tuned mass damper OR dynamic vibration absorber mounted on GM cryocooler cold head MRI magnet, damper motion sensed for wear diagnosis patent": used US4862697A.
2. "in-situ blocked force identification source characterization two-load method using locked and unlocked tuned mass damper known added mass machinery condition monitoring": used DAGA 2010 and the ISO 20270 reference in [US 12,050,125](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12050125).
3. "cryocooler cold head failure prediction accelerometer vibration displacer seal wear MRI magnet monitoring patent heater duty cooling margin": used US 7,515,973, EP2326893B1 and the 2017 paper.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/lockable-tuned-mass-damper-as-a-self-calibrating-wear-gauge-for-4-k-cryocooler-cold-heads)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-lockable-tuned-mass-damper-as-a-self-calibrating-wear-gauge-for-4-k-cryocooler-cold-heads)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-lockable-tuned-mass-damper-as-a-self-calibrating-wear-gauge-for-4-k-cryocooler-cold-heads)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Lockable-Tuned-Mass-Damper-as-a-Self-Calibrating-Wear-Gauge-for-4-K-Cryocooler-Cold-Heads.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Lockable-Tuned-Mass-Damper-as-a-Self-Calibrating-Wear-Gauge-for-4-K-Cr.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Lockable-Tuned-Mass-Damper-as-a-Self-Calibrating-Wear-Gauge-for-4-K-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/lTzIpwSl__1fY2ZMA2HlOTD7kfL2iGj2VOpKM3DwH08)
- [View Implementation Guide on Arweave](https://arweave.net/XwnAf0Vb7v54dWIsjYv6P8djxiKaTT-jZv8AoXWj6PI)

**Suggested Citation:**
> Unpatentable.org (2026). *Lockable Tuned Mass Damper as a Self-Calibrating Wear Gauge for 4 K Cryocooler Cold Heads.* Defensive Publication Series.
> https://unpatentable.org/innovation/lockable-tuned-mass-damper-as-a-self-calibrating-wear-gauge-for-4-k-cryocooler-cold-heads

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Quantum Computing Hardware",
  "published": "2026-12-26",
  "arweave_main_tx": "lTzIpwSl__1fY2ZMA2HlOTD7kfL2iGj2VOpKM3DwH08",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "XwnAf0Vb7v54dWIsjYv6P8djxiKaTT-jZv8AoXWj6PI",
  "value_unlocked": "$0.89B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
