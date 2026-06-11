# Research: sources/llvm-project/clang/test/Sema/attr-type-safety.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-type-safety.c`
Purpose: tests Clang’s type-safety/tagging attributes used for MPI-style APIs: `type_tag_for_datatype` and `pointer_with_type_tag`. Important symbols are malformed tag declarations `datatype_wrong*`, valid tags `A_tag/B_tag/C_tag/D_tag`, and function annotations `wrong1`-`wrong6`, `A_func`, `C_func`. Integration role: exercises attribute argument shape, bounds checking on parameter indices, and type lookup; study note: this is pure semantic metadata validation, not runtime safety instrumentation.
