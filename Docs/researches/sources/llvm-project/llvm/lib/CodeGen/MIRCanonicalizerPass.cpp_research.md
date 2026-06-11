# Research: sources/llvm-project/llvm/lib/CodeGen/MIRCanonicalizerPass.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRCanonicalizerPass.cpp`
- Purpose: canonicalization pass for MIR diffs/tests by renaming vregs deterministically, locally propagating copies, and pseudo-rescheduling instructions.
- Important symbols/configuration: hidden option `canon-nth-function`, `GetRPOList`, `rescheduleCanonically`, `rescheduleLexographically`, `propagateLocalCopies`, `doDefKillClear`, `runOnBasicBlock`, `VRegRenamer`.
- Dependencies: `MIRVRegNamerUtils`, reverse postorder CFG traversal, `MachineRegisterInfo`, local block splicing, stringified instruction ordering.
- Integration role: test/debugging infrastructure rather than optimization. It makes MIR output more stable across unrelated pass/schedule variation.
- Risks: “pseudo-scheduling” is intentionally heuristic and local. It ignores loads/stores, treats some defs as pseudo-idempotent, and clears kill/dead flags, so it should not be mistaken for a semantics-preserving production optimization pass without verifier support.
- Study notes: three main transforms happen per block in order: copy propagation, local rescheduling, vreg renaming. The scheduling logic relies on printed instruction text for lexicographic ordering.
