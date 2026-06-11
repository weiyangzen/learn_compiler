# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-late-parsed-struct-ptrs.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-late-parsed-struct-ptrs.c`
Purpose: late-parsed matrix for `counted_by_or_null` on struct pointer members. Important symbols parallel the non-null file: valid decl-position cases, type-position failures due to non-late parsing, void/function/FAM restrictions, anonymous-scope lookup failures, nested-pointer TODOs, and non-pointer rejections. Integration role: ensures nullable pointer semantics stay aligned with `counted_by` while keeping distinct diagnostics/warnings (`sized_by_or_null` notes for `void*`). Risks/study notes: current parser behavior still treats type-position uses as declaration attributes, which the comments call out as temporary.
