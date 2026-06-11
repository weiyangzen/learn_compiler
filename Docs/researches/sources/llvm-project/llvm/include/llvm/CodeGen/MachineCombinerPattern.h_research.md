# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineCombinerPattern.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineCombinerPattern.h`
- Purpose: shared enum definitions for machine combiner pattern matching and optimization objectives.
- Important symbols: `CombinerObjective` (`MustReduceDepth`, `MustReduceRegisterPressure`, `Default`) and `MachineCombinerPattern` values (`REASSOC_*`, `ACC_CHAIN`, `TARGET_PATTERN_START`).
- Dependencies/integration: target combiner logic can extend from `TARGET_PATTERN_START`; objective enum makes profitability policy explicit.
- Risks/study notes: this is a protocol/header contract rather than implementation; target-specific pattern numbering must remain consistent with consumers.
