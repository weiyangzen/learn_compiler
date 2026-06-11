# Research: sources/llvm-project/clang/test/Sema/incompatible-function-pointer-types.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/incompatible-function-pointer-types.c`
Purpose: proves function-pointer mismatches can be controlled separately from generic incompatible-pointer diagnostics. Important symbols/config: `MyFnTyA`, `bar(char*, int*)`, `foo(MyFnTyA)`, and runs toggling `-Wno-error=incompatible-pointer-types` vs `-Wno-error=incompatible-function-pointer-types`; integration role is subgroup severity plumbing; risk/study note: same source drives both warning families.
