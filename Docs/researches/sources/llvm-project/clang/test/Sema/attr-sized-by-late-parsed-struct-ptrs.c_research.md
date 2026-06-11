# Research: sources/llvm-project/clang/test/Sema/attr-sized-by-late-parsed-struct-ptrs.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-sized-by-late-parsed-struct-ptrs.c`
Purpose: late-parsed `sized_by` coverage for struct member pointers, contrasting declaration-position success with type-position failures that still are not late parsed. Important groups cover complete/incomplete/void/function-pointer pointees, structs with flexible array members, anonymous subobjects, and TODO-marked type-attribute cases; study note: this file is explicitly documenting current parser limitations, not just intended semantics.
