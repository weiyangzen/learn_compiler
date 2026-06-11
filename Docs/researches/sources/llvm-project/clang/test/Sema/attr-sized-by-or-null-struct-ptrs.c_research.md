# Research: sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-struct-ptrs.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-struct-ptrs.c`
Purpose: main semantics test for `sized_by_or_null` on struct pointer members in both declaration and type positions. Important content covers complete/incomplete/void/function-pointer pointees, flexible-array-member pointees, anonymous structs, nested pointers, and mistaken use on arrays/non-pointers; risk is the current declaration-attribute parsing loophole that still allows some nested/type-position patterns.
