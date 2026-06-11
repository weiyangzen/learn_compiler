# Research: sources/llvm-project/clang/test/CodeGen/stackrealign.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/stackrealign.c`
Purpose: minimal check that `-mstackrealign` adds the `"stackrealign"` function attribute. Empty `test1` is sufficient because only the attribute set matters. Risk is dropped target option propagation.
