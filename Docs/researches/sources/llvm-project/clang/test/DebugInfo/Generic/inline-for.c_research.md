# Research: sources/llvm-project/clang/test/DebugInfo/Generic/inline-for.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/inline-for.c`
Purpose: ensures a `phi` in lowered `for`-condition control flow carries a debug location, here line `0`. Key symbol is `func` and the `land.end` phi. Integration is location assignment on synthesized PHIs/short-circuit CFG; risk is stripped or mis-scoped PHI locations.
