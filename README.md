# Skill Scrubbing with Deployed-Model Fault Replay and In-Sync Reader Leases for Clinical AI

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Ethical AI](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=ethical-ai)

---

### Why We Invented This Technology
Clinicians, and next the students and junior staff who learn with AI from day one, are losing the ability to work unaided. A 2025 Lancet Gastroenterology & Hepatology study in Poland found endoscopists' unaided adenoma detection fell from about 28% to about 22% after months of routine AI assistance. No hospital, licensing board or AI vendor measures unaided skill, because the AI-plus-human numbers look fine and vendors gain from dependence. As a rough estimate, tens of millions of clinicians and several hundred million patients a year will rely on AI-assisted reads within a decade. The cost is missed cancers and errors during every AI outage, model drift or out-of-distribution case. The window closes in roughly 5-10 years, as the last cohort trained without AI retires and no one is left to hold the baseline or teach the skill.

### The Innovation
## Abstract
Skill Scrubbing treats the human reader as the backup path of an AI-assisted diagnostic system and tests that path the way storage systems scrub disks for latent faults. Truth-matured archived cases on which the currently deployed AI version actually errs are replayed, with that erroneous output, as indistinguishable worklist items at other sites. Each reader's catch rate per competency cell is held as a time-discounted Bayesian lease that expires without fresh evidence. Lease state drives three actions: scrub scheduling, routing of AI-uncertain live cases to an in-sync reader set, and targeted catch-up replay. No live patient ever loses AI assistance. The system detects and counteracts deskilling inside routine workflow.

## Background & Prior Work
Evidence of AI-induced skill loss is accumulating. Dratsch et al. (Radiology 2023) showed that wrong AI suggestions degrade mammography readers at all experience levels, and Budzyń et al. (Lancet Gastroenterol Hepatol 2025) reported lower unaided adenoma detection after routine AI exposure. Published countermeasures are proposals, not built systems:
- **Blind-first reading:** Karunanayake et al. (2026) propose confidence-stratified triage with blind-first reads and random blinded audit.
- **Protected assessments:** Grover proposes periodic assessments that include "plausible AI error" cases.
- **Mis-skilling endpoints:** The BRACE framework defines known-wrong-AI test endpoints.
- **AI-free quotas:** A point-of-care ultrasound paper proposes an aviation-style quota of unaided scans.
- **Older analogues:** Aviation-security Threat Image Projection and the CLIA 10% cytology rescreen.

None of these specifies (a) faults drawn from the deployed model version's real errors on outcome-verified cases, (b) an expiring, evidence-discounted competence state, or (c) coupling of that state to live case routing. Skill Scrubbing supplies all three as one closed loop.

## Competitive Landscape & Strategic Edge
AI-monitoring vendors and PACS/RIS suppliers monitor the algorithm: drift, concordance, "agree with AI?" buttons. Peer-review products such as RADPEER-style scoring sample human reports without conditioning on AI error. Credentialing bodies test skill offline and infrequently. The blind spot is that all of them track marginal accuracy, which stays high while the AI is right. The safety-relevant quantity is conditional: the probability the human is right given the AI is wrong. That quantity is invisible in live data for months and rare per reader. A federation-level fault catalog, regenerated on every model update, makes it measurable weekly per reader. Open publication keeps this safety layer from being locked to one vendor's ecosystem.

## Core Concept
**Principle.** In replicated storage, a corrupted backup is discovered only when the primary fails, unless a scrubber proactively reads and verifies it. Here the AI is the primary path and the reader is the backup. The scrubbed quantity is the catch rate κ(i,c) = P(reader i's final decision is correct | deployed AI output is wrong) for competency cell c. A cell is a routing group that is observable from the order (modality × anatomy or indication) crossed with a fault type: false negative, false positive, mislocalization or wrong severity. Three components act on κ: a Fault Catalog, a Lease-based Scrub Scheduler and an In-Sync Reader Set (ISR) router.

**Fault Catalog (version-pinned shadow re-inference).**
1. Participating sites contribute de-identified cases (DICOM PS3.15 Annex E profile) only after ground truth matures. Maturity means histopathology, 12–24-month follow-up, or adjudication by at least three readers.
2. On every release of AI model version v, a federation coordinator runs v over the archive in shadow mode.
3. Cases where the output of v is discordant with truth form the fault set F_v. Each is stored with the model's actual erroneous output, tagged by cell and by a difficulty stratum (tercile of the reference cohort's catch rate).
4. A smaller set of AI-correct matched controls is drawn at 20–30% of scrub volume, so that an unusual case does not imply the AI is wrong.
5. F_v is escrowed. The AI vendor receives aggregate counts only.
6. An exposure ledger of salted hashes per reader ensures no reader sees a case twice or receives a case from their own institution. A case is retired after about 200 exposures (design parameter).

**Injection and interception.** A worklist plug-in inserts scrub cases as ordinary studies. Each carries synthetic demographics consistent with the image, an accession number in local format and a medical record number from a reserved range. The pinned AI output is displayed through the normal result channel (for example IHE AI Results). The reader reports as usual. At sign-off, a fail-closed interceptor at the reporting boundary quarantines the report so it never reaches the health record, and scores it against truth. It then performs "read repair": the reader is shown the truth, the AI's error and the annotated region. Readers give standing consent to an undisclosed scrub fraction, as in blind proficiency testing.

**Lease state.** Each (i,c) holds a Beta posterior with evidence discounted toward a prior:
- α ← α₀ + γ^Δt·(α − α₀) + x
- β ← β₀ + γ^Δt·(β − β₀) + (1 − x)

Here x = 1 for a caught fault, Δt is in days, γ = 2^(−1/H) and α₀ = β₀ = 1. The half-life H is initialised at 90 days (range 60–180) and later refit per cell by maximum likelihood on scrub outcomes, as in half-life regression. The lease is live if and only if the 10th-percentile lower bound L(i,c) of the posterior is at or above κ_min(c). The floor κ_min(c) is set at 80% of the median catch rate of a reference cohort baselined at launch, ideally including pre-AI-trained readers. Because discounting widens the posterior, a lease expires by itself when scrubbing stops.

Worked estimate: steady-state effective evidence is n_eff ≈ r·H/ln 2 for scrub rate r. A reader with true κ = 0.70 and floor 0.50 holds a lease at n_eff ≈ 20, which gives a lower bound of about 0.56 by normal approximation. That requires r ≈ 0.15 fault scrubs per day per cell, or about one per week. For 10 cells plus controls this is about 2 scrubs per day, roughly 2–4% of a workload of 60–100 studies per day (estimate).

**Scheduler and ISR routing.** Each day the scheduler fills each reader's scrub budget (default cap 5% of volume) greedily by repair priority:

P(i,c) = w_c · λ_c · n(i,c) · max(0, κ_min(c) + m − L(i,c))

- w_c is a harm weight.
- λ_c is the deployed version's per-case error rate in the cell. It comes from truth-matured live cases and is multiplied up when a drift monitor alarms.
- n(i,c) is the reader's live share of the cell.
- m is a safety margin of 0.05.

Catalog samples are reweighted to the live fault mix. A reader is in-sync for a routing group when both the false-negative and false-positive leases are live. Live cases with AI uncertainty or out-of-distribution scores above threshold go preferentially to in-sync readers. So do all cases in a group during a drift alarm. If fewer than k_min = 2 in-sync readers are on shift, the group is "under-replicated". Flagged cases then switch to commit-before-reveal: the AI output is sealed until the reader commits a hash-logged provisional read, then revealed before sign-off. A remote in-sync second read is also requested from the federation. The AI is always revealed before finalisation, so no patient loses its protection.

**Reversal and validity.** An expired lease triggers catch-up. Scrub density in that cell rises up to threefold, drawn from the fault types and difficulty strata the reader missed, until the lower bound recovers. The same cell runs commit-before-reveal on live cases in the meantime. As an anti-entropy check, live cases whose truth later matures and where the AI erred are scored at half weight and compared with scrub-derived κ. A persistent gap signals that scrubs are being recognised.

**Optional embodiment.** Synthetic faults can be created by suppressing or altering correct AI marks, to rehearse outage and drift modes not yet observed. The risk is that unrealistic error patterns teach the wrong heuristics, so this is secondary.

## Physics & Logical Feasibility
The system is software layered on existing worklist, AI-result and reporting interfaces and needs no new hardware. Its statistics are standard: discounted Beta–Bernoulli updating, credible bounds and greedy priority scheduling. Evidence requirements follow from the stated formulas. About 20 effective observations per cell are sustainable at one scrub per cell per week.

Critical assumptions:
- **Catalog supply.** Fault catalogs must be large enough. An archive of 50,000 positives read by a model with 90% sensitivity yields about 5,000 false-negative faults (arithmetic illustration).
- **Reference truth.** Truth labels must be reliable. Remaining "faults" of strong models will increasingly be label noise and need adjudication.
- **Indistinguishability.** Scrubs must be hard enough to tell from live work that κ generalises. This is tested, not assumed, by the scrub–live concordance check.
- **Reversal.** That feedback-rich replay restores skill is a hypothesis grounded in deliberate-practice principles. It requires trial confirmation.

## Implementation Readiness & Key Constraints
Roadmap:
- **Year 0–1:** Build the coordinator, worklist plug-in and fail-closed interceptor. Assemble a truth-matured archive for chest radiography and mammography. Baseline the reference cohort.
- **Year 1–2:** Pilot at 3–5 sites, validating interceptor safety and scrub–live concordance.
- **Year 2–4:** Federate to 30 or more sites and refit half-lives.
- **Year 4–5:** Extend to digital pathology, ECG, dermatology and endoscopy video.

Estimated total cost is $25–40M, well under the ceiling. This covers software, archive curation and adjudication, multi-site validation and governance.

Constraints:
- Cross-site data-sharing agreements.
- Realistic handling of prior studies. Initially, select cases that are interpretable without priors.
- Model vendors must permit shadow inference and version pinning.
- Labour agreements should treat leases as safety routing signals, not disciplinary records.

## Utility & Purpose
The system answers a question no current tool answers continuously: if the AI is wrong on this kind of case today, who on shift will catch it? Beneficiaries:
- **Patients:** Fewer uncaught AI errors.
- **Clinicians:** Private, specific feedback and protected skill.
- **Hospitals and insurers:** Quantified residual risk, R_c = λ_c·(1 − κ̄_c).
- **Regulators:** A measurable basis for "meaningful human oversight".

Immediate use cases are screening mammography, chest imaging, digital pathology and ECG over-reading. In these fields AI-first workflows are spreading and outcome-verified archives exist. The launch baseline also preserves a quantitative record of pre-AI-generation performance before that cohort retires.

## Potential Applications & Impact
Beyond diagnosis, the same loop applies wherever archived, outcome-verified cases and a versioned AI exist:
- Pharmacovigilance triage.
- Clinical laboratory autoverification.
- Industrial non-destructive testing.
- Air-traffic and process-control decision support, using simulator replays.
- AI-assisted code or legal review.

For research, the federation yields the first longitudinal, per-cell dataset of human catch rates conditioned on real model errors. That enables empirical skill half-lives, studies of never-skilling in trainees, and evaluation of interface designs.

In the long term, in-sync reader-set size becomes a deployable safety metric. Procurement or regulation could require a minimum number of in-sync humans per shift before an AI version is promoted. That would align model rollout with the human system's verified capacity to absorb its failures.

## Market/Adoption Feasibility (If Applicable)
Marginal cost is dominated by reader time, at 2–5% of volume (estimate). This is comparable to accepted quality-assurance overheads such as peer review and the CLIA cytology rescreen. Software integrates through existing DICOM, HL7 FHIR and IHE interfaces. Adoption drivers include liability exposure from AI drift, emerging human-oversight obligations for high-risk AI, and insurer or accreditor interest in a quantified fallback metric. Barriers are data-sharing governance, clinician acceptance of covert test cases, and vendor cooperation on version-pinned inference. An open specification lets PACS and AI-platform vendors implement compatible plug-ins, while a non-profit federation holds the escrowed catalog.

## Risk & Counterarguments
- **Scrub recognition.** In low-prevalence screening, an AI-missed positive is disproportionately likely to be a scrub. Readers may infer this after detecting it and become more vigilant, inflating κ. The concordance check quantifies the effect but cannot eliminate it.
- **Interceptor failure.** This could leak a synthetic report into a record. Fail-closed design and reserved identifiers are mandatory.
- **Catalog shift.** Catalog faults may not represent novel drift failures.
- **Label noise.** Noisy truth can penalise correct readers.
- **Misuse.** Leases could be used for discipline, eroding trust and inviting gaming.
- **Consent.** Covert testing requires institutional ethics approval.
- **Throughput.** Lost reading capacity is a real cost in understaffed services.

## Open Questions & Future Research Directions
- How fast does κ actually decay, and does it track calendar time or the count of assisted reads?
- Does catch-up replay restore durable skill or only scrub-specific recognition?
- What floor is appropriate for trainees who never had unaided baselines?
- Can privacy-preserving or generative case synthesis extend rare-fault catalogs without unrealistic artefacts?
- How should cells be defined for language-model assistants whose errors are free-text?
- Can lease posteriors be shared across employers as portable, clinician-owned credentials?

Formal work is needed on scrub-budget allocation under joint staffing constraints and on min-ISR thresholds as release gates for model updates.

## Novelty Threshold Justification
**Medium Novelty.** Search found that seeding known-wrong AI cases and blind-first reading are already proposed. The sources are [Grover](https://samirgrovermd.substack.com/p/collective-deskilling), [BRACE](https://www.frontiersin.org/journals/digital-health/articles/10.3389/fdgth.2026.1887161/xml), [Karunanayake et al.](https://pubmed.ncbi.nlm.nih.gov/42949520/) and catch-rate metrics in the [Oversight Quality Index](https://www.alphaxiv.org/abs/2609.measuring-oversight-ai-decision-systems.pdf). The concept was therefore narrowed. What was not found is the combination of:
1. Fault catalogs regenerated by version-pinned shadow re-inference of the deployed model over a federated truth-matured archive.
2. Self-expiring, evidence-discounted competence leases.
3. Repair-priority scrub scheduling.
4. In-sync-reader-set routing with a minimum-replica invariant.
5. Scrub–live anti-entropy validation.

No patent search was productive, so patent-level novelty is unverified.

## References & Prior Art Checks
From search:
- Karunanayake et al., Radiology: Artificial Intelligence 2026: https://pubmed.ncbi.nlm.nih.gov/42949520/
- Grover, "Collective deskilling": https://samirgrovermd.substack.com/p/collective-deskilling
- BRACE framework: https://www.frontiersin.org/journals/digital-health/articles/10.3389/fdgth.2026.1887161/xml
- Real-World Monitoring of AI in Radiology: https://pmc.ncbi.nlm.nih.gov/articles/PMC12568762/
- Preserving Clinical Skills in AI-Enabled POCUS: https://pmc.ncbi.nlm.nih.gov/articles/PMC13856366
- Oversight Quality Index: https://www.alphaxiv.org/abs/2609.measuring-oversight-ai-decision-systems.pdf

From recall:
- Dratsch et al., Radiology 2023;307(4):e222176
- Budzyń et al., Lancet Gastroenterol Hepatol 2025
- Gray & Cheriton, "Leases", 1989
- Schwarz et al., disk scrubbing, 2004
- Settles & Meeder, half-life regression, 2016
- Threat Image Projection; CLIA cytology rescreen

**Prior art searched:**
1. "threat image projection radiology workflow inserted known cases radiologist vigilance AI automation bias monitoring". Used the Korean Journal of Radiology monitoring review and an emergency-radiology review that cites Dratsch. No radiology use of Threat Image Projection was found.
2. "system to detect clinician deskilling from AI assistance in workflow: withheld AI reads, seeded test cases with known AI errors, skill decay monitoring". Used Karunanayake, Grover, BRACE and the POCUS paper.
3. "patent maintaining operator skill automation: inject archived cases with incorrect AI output to measure human override rate, schedule by skill decay model". Used the Oversight Quality Index. No patents were returned.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/skill-scrubbing-with-deployed-model-fault-replay-and-in-sync-reader-leases-for-clinical-ai)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-skill-scrubbing-with-deployed-model-fault-replay-and-in-sync-reader-leases-for-clinical-ai)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-skill-scrubbing-with-deployed-model-fault-replay-and-in-sync-reader-leases-for-clinical-ai)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Skill-Scrubbing-with-Deployed-Model-Fault-Replay-and-In-Sync-Reader-Leases-for-Clinical-AI.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Skill-Scrubbing-with-Deployed-Model-Fault-Replay-and-In-Sync-Reader-Le.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Skill-Scrubbing-with-Deployed-Model-Fault-Replay-and-In-Sync-Reader-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/acqpcqQqNjk4xQNB_ED5TWkoTA9mHuUP81SRNO9YLMs)
- [View Implementation Guide on Arweave](https://arweave.net/zchPUUgu3VEi-ypRK3-MK5qzMfQ8Hq3fYjNzqD8Z_Qg)

**Suggested Citation:**
> Unpatentable.org (2026). *Skill Scrubbing with Deployed-Model Fault Replay and In-Sync Reader Leases for Clinical AI.* Defensive Publication Series.
> https://unpatentable.org/innovation/skill-scrubbing-with-deployed-model-fault-replay-and-in-sync-reader-leases-for-clinical-ai

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Ethical AI",
  "published": "2026-12-13",
  "arweave_main_tx": "acqpcqQqNjk4xQNB_ED5TWkoTA9mHuUP81SRNO9YLMs",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "zchPUUgu3VEi-ypRK3-MK5qzMfQ8Hq3fYjNzqD8Z_Qg",
  "value_unlocked": "$37B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
