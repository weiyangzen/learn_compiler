# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-struct-ptrs.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-struct-ptrs.c`
Purpose: baseline matrix for `counted_by` on struct pointer fields. Important cases include allowed complete/incomplete pointers, `void*` GNU-extension warnings, function pointer vs function type separation, FAM-containing pointees, anonymous scopes, type-position spellings, nested pointers, and non-pointer misuse. Integration role: canonical non-null regression test for field-level counted-pointer semantics. Risks/study notes: several comments mark cases currently accepted only because type-position parsing still behaves like a declaration attribute.
