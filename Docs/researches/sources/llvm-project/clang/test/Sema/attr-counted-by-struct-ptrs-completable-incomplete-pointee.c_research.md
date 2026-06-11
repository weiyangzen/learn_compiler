# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-struct-ptrs-completable-incomplete-pointee.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-struct-ptrs-completable-incomplete-pointee.c`
Purpose: non-null counterpart to the large incomplete-pointee nullable test. Important symbols mirror the `or_null` file (`CBBufDeclPos`, `CBBufTyPos`, union/enum cases, completed-type retests), but diagnostics recommend `__sized_by` instead. Integration role: proves `__counted_by` declarations can exist on incomplete pointees while all meaningful use is blocked until completion. Risks/study notes: same documented gaps remain around tentative definitions and taking addresses of counted pointers in the bounds-safety model.
