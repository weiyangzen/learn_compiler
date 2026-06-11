# Research: sources/llvm-project/clang/test/CodeGen/builtin-preserve-access-index.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-preserve-access-index.c`
General access-index lowering test for arrays, structs, unions, nested aggregates, flexible pointer arithmetic forms, and bitfield-containing layouts. The key symbols are the `unitN` functions and macro `_`; integration-wise it ensures Clang emits preserve intrinsics instead of plain GEPs only for eligible address computations, with debug metadata binding the access path to concrete `DICompositeType`s.
