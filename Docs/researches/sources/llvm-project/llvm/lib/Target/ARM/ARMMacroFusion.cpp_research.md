# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMMacroFusion.cpp

Source group: `group-006482-0c67b1b72eab`
Grouped report: `Docs/researches/groups/group-006482-0c67b1b72eab_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMMacroFusion.cpp`
- Purpose: defines ARM macro-fusion scheduling predicate for the generic macro-fusion DAG mutation.
- Important symbols/config:
  - `isAESPair`: fuses `AESE -> AESMC` and `AESD -> AESIMC`.
  - `isLiteralsPair`: fuses `MOVi16 -> MOVTi16` literal materialization.
  - `shouldScheduleAdjacent`: enables those patterns only if subtarget reports `hasFuseAES()` or `hasFuseLiterals()`.
  - `createARMMacroFusionDAGMutation()` returns `createMacroFusionDAGMutation(shouldScheduleAdjacent)`.
- Dependencies:
  - Depends on `ARMSubtarget`, `MacroFusion.h`, and scheduler mutation interfaces.
- Integration role:
  - Pure scheduler hinting layer; it does not transform instructions, only asks the scheduler to keep eligible pairs adjacent.
- Risks:
  - Pattern set is intentionally tiny; missing profitable pairs is possible, but incorrect fusion risk is low because matching is exact and feature-gated.
- Study notes:
  - `FirstMI == nullptr` support lets the generic scheduler query whether `SecondMI` can be the second half of any fusible pair.
