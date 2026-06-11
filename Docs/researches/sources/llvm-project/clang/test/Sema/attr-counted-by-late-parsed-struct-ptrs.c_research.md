# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-late-parsed-struct-ptrs.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-late-parsed-struct-ptrs.c`
Purpose: large late-parsing matrix for `counted_by` on struct pointer members. Important cases cover decl-position success, type-position failures due to missing late parsing, pointee legality across incomplete/void/function/FAM-containing types, anonymous scopes, nested pointers, and non-pointer misuse. Integration role: this is the main regression surface for how `counted_by` should behave when field lookup happens after `ActOnFields`. Risks/study notes: many `TODO` comments mark current gaps, especially type-position parsing, parent-scope lookup from anonymous structs, and nested pointer policy under bounds-safety.
