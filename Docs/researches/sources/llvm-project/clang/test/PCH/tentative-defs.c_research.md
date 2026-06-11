# Research: sources/llvm-project/clang/test/PCH/tentative-defs.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/tentative-defs.c`
Purpose: checks that tentative definitions serialized in a PCH don’t get emitted twice on use. It depends on `tentative-defs.h` defining `variable` and `incomplete_array[]`, then inspects emitted LLVM IR to ensure each common symbol appears once. Integration role is linkage/emission deduplication for tentative defs.
