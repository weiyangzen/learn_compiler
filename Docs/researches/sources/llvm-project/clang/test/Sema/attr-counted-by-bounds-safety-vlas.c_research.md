# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-bounds-safety-vlas.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-bounds-safety-vlas.c`
Purpose: tests `counted_by` flexible-array restrictions specifically under `-fexperimental-bounds-safety`, where semantics are stricter than the baseline mode. Important symbols are structs with flexible array members and arrays of those structs (`buffer_of_structs_with_*_vla`). Integration role: confirms bounds-safety mode upgrades prior warning-style behavior into hard errors when element size is runtime-unknown due to nested FAMs. Study note: the comments explicitly tie this file to `attr-counted-by-vla.c` and highlight mode-dependent divergence.
