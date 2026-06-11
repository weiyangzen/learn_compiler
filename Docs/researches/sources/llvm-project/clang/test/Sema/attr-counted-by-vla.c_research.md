# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-vla.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-vla.c`
Purpose: core `counted_by` test for C99 flexible array members. Important symbols cover same-struct field lookup, named/unnamed substruct visibility, outside-struct/global misuse, self-reference, integer-type requirements, pointer-vs-FAM applicability, incomplete/void/function element types, and nested-FAM element-size issues. Integration role: this is the main Sema suite for FAM annotations, including temporary warning behavior for arrays of structs that themselves contain flexible arrays. Risks/study notes: warning text explicitly marks future tightening from warning to error for nested-FAM element cases.
