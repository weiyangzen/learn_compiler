# Research: sources/llvm-project/clang/test/Layout/ms-x86-bitfields-overflow.c

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-bitfields-overflow.c`
Purpose: regression test for oversized `_BitInt` bit-field packing under `#pragma ms_struct on`, specifically guarding against overflow of the internal storage-unit tracker. `struct A` and `struct B` are minimal reproductions: the expected layouts require adjacent fields to stay in one storage unit despite very large `_BitInt(N)` element types. Integration role: this protects an internal implementation detail that previously used too small a type; risk is silent field-splitting and incorrect `sizeof` for very large bit-field carriers.
