# Research: sources/llvm-project/llvm/include/llvm/TargetParser/AArch64FeatPriorities.inc

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/AArch64FeatPriorities.inc`
- Purpose: ordered enum for AArch64 FMV feature priorities.
- Important symbols: `enum FeatPriorities`, ending with `PRIOR_MAX` and explicit P-state-like reserved priorities `PRIOR_P0`..`PRIOR_P7`.
- Dependencies: included into `AArch64TargetParser.h`; used with static assertions limiting enum range.
- Integration role: separates “feature exists” from “feature priority rank” for FMV sorting/selection.
- Risks/study notes: numeric order matters. The gap introduced by `PRIOR_P0 = 120` suggests external bit layout constraints; additions before/after that boundary must respect the static assert and consumers of priority bitmasks.
