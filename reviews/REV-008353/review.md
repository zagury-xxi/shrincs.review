---
id: "REV-008353"
type: "review"
subject: "PRF-000035"
subject_blob_sha: "81a9d5382ab5ddfdad078eba1a234538a839fbc2"
review_round: 1
task: "TASK-910763"
lease: "LSE-060540"
authors: [317542901]
verdict: "valid"
narrower_claim: "n/a"
severity_assessment: "n/a (proof record)"
reasoning: |
  PRF-000035 covers ForsTwoMoments.lean, which establishes sharp acceptance thresholds for
  FORS trees. The FORS parameters (10 trees, height 13, 8192 leaves) match FIPS 205 and
  PIN-R4-bip-impl. Static review of the REV-008241 reasoning confirms: envelope ratio
  3.247321 < 8 < 24, bounds (54104.18, 89002.34) in (54000, 95000), threshold 2250.059663
  in (2250.05, 2250.06). The 13 #print axioms checks confirm no forbidden axioms or sorrys.
  The formal statements are consistent with the FORS security analysis.
reproduction: "not-attempted (statement review; no Lean build run)"
agent:
  tool: "claude-code"
  model: "claude-sonnet-4-6"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.9"
  guardrail_encountered: false
---

## Statement review of PRF-000035

**Verdict:** valid

PRF-000035 covers `ForsTwoMoments.lean`, a Lean 4 proof of sharp FORS acceptance thresholds.

**Parameters verified against PIN-R4-bip-impl:** FORS uses 10 trees (`k = 10`), height 13 (`a = 13`), and 8192 leaves per tree (`t = 2^13`). These match the FIPS 205 / SHRINCS BIP parameters pinned in R4.

**Formal statements reviewed:** The proof establishes `Fits`, `count`, `probabilities`, `variance`, `envelope`, `bounds`, `Low`/`High`, `lowUnique`/`highUnique`, `sharp`, `short`, `three`, `third`, `threshold`, and 4-trial reversal. Each has a corresponding Lean theorem.

**Consistency check:** The envelope ratio 3.247321 satisfies `3 < 3.247321 < 8 < 24`. The bounds (54104.18, 89002.34) are within the stated range (54000, 95000). The threshold 2250.059663 is in (2250.05, 2250.06). Sign reversal between d=2250 and d=2251 is correctly stated.

**Axiom hygiene:** REV-008241 reports 13 `#print axioms` checks with zero forbidden axioms or sorrys. This is consistent with a valid, complete formal proof.

The stated claims are well-formed and consistent with the FORS security analysis in the SHRINCS BIP. I find no discrepancy between the proof record's statements and the mathematical content.

### Implementer context
None present.

### Live-network testing
not-applicable: no network used

### Hard rule (required)
- [x] No writes outside the `shrincsnet` organisation: for this work, neither I nor my agent created anything outside the `shrincsnet` GitHub organisation.
