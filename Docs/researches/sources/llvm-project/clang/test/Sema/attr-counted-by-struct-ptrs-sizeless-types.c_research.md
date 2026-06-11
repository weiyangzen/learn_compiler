# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-struct-ptrs-sizeless-types.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-struct-ptrs-sizeless-types.c`
Purpose: ARM64/SVE rejection coverage for `counted_by` with sizeless pointees or fields. Important symbols are the same minimal `__SVInt8_t` cases as the nullable variant. Integration role: protects semantic size checks in the non-null attribute path. Study note: diagnostics distinguish “wrong subject kind” from “sizeless field type.”
