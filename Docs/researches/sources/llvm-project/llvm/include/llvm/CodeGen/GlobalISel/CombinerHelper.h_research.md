# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/CombinerHelper.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/CombinerHelper.h`
- Purpose: large library of reusable match/apply transforms for GlobalISel combines across scalar, vector, memory, pointer, compare, cast, min/max, div/rem, funnel shift, saturating/truncating, and FP fusion cases.
- Important symbols: constructor captures `MachineIRBuilder`, `MRI`, observer, optional value tracking/MDT/legalizer info, and target interfaces; many `match*`/`apply*` helpers expose granular transforms, while `tryCombine` is the umbrella dispatcher.
- Dependencies/integration: depends broadly on Generic MIR op wrappers, legality queries, target lowerings/register banks, dominator info, and known-bits/value-tracking style reasoning.
- Risks/study notes: this is a dense transformation surface with many legality/profitability preconditions; pre-legalize vs post-legalize mode materially changes allowed rewrites; helper-private routines show address-mode preservation and NaN behavior are explicit subtlety points.
