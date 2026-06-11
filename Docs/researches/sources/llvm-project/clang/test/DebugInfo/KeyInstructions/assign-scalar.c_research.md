# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/assign-scalar.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/assign-scalar.c`
Purpose: exhaustive scalar-assignment key-instruction test covering plain assignment, chained assignment, compound assignment, inc/dec, comma operator, and grouped loads/stores. Important globals are `g/h/i` and atom groups `1..12` in `fun()`. Integration is source-atom grouping policy for expression trees; risk is substantial because many exact group/rank choices are policy-sensitive.
