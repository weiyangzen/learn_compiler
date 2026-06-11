# Research: sources/llvm-project/clang/test/Sema/attr-malloc.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-malloc.c`
Purpose: checks the classic `malloc` attribute’s subject and return-type restrictions, and that accepted functions lower to LLVM `noalias`. Important symbols are explicit `malloc`, `xalloc`, `xalloc2`, and pointer-return vs non-pointer-return variants. Integration role: bridges Sema validation with IR generation, as shown by the embedded `grep` expectations for emitted `noalias`. Study note: function-pointer declarations with the attribute are intentionally warned because the attribute applies to the function, not the pointer object.
