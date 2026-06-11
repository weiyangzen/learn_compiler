# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-struct-ptrs-completable-incomplete-pointee.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-struct-ptrs-completable-incomplete-pointee.c`
Purpose: exhaustive lifecycle test for `__counted_by_or_null` pointers whose pointee types start incomplete and later become complete. Important symbols are `CBBufDeclPos`, `CBBufTyPos`, and union/enum variants; each is exercised through initialization, assignment, arithmetic, indexing, address-taking, call passing, globals, tentative definitions, then re-tested after the type definition appears. Integration role: this is a deep semantic/ABI safety test proving Clang accepts the declaration but blocks use until `sizeof(pointee)` is known, with notes steering users toward `__sized_by_or_null`. Risks/study notes: comments flag current holes around tentative definitions and address-of restrictions under the bounds-safety language model.
