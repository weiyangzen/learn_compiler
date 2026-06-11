# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-struct-ptrs.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-struct-ptrs.c`
Purpose: baseline semantic matrix for `counted_by_or_null` on struct pointer fields without relying on late parsing for declaration order. Important cases include legal complete/incomplete pointers, GNU-extension `void*` warnings, function-pointer vs function-type distinction, pointees with flexible array members, anonymous structs, type-position forms, nested pointers, and non-pointer rejection. Integration role: this is the main non-bounds-safety regression suite for nullable counted pointers. Risks/study notes: comments document current parser quirks where type-position attributes are treated as declaration attributes, allowing some cases that should eventually be rejected.
