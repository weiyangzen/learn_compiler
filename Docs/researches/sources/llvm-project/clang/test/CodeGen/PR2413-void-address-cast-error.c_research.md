# Research: sources/llvm-project/clang/test/CodeGen/PR2413-void-address-cast-error.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PR2413-void-address-cast-error.c`
Purpose: regression smoke test for pointer arithmetic expressed through integer casts on `void *`; `f()` casts `addr` to `long int`, adds `7L`, then casts back, and the test only requires successful IR emission; integration role is ensuring the frontend can lower dubious-but-legal pointer/integer casts without crashing; risk/study note: there are no semantic assertions about provenance or optimization.
