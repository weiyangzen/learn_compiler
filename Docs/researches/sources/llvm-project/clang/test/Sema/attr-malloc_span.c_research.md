# Research: sources/llvm-project/clang/test/Sema/attr-malloc_span.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-malloc_span.c`
Purpose: validates `malloc_span` on functions returning “span-like” two-field structs. Important symbols are `span`/`span2` accepted layouts and rejecting cases for incompleteness, non-struct returns, extra fields, function pointers, enums/bitints as length fields, and too-narrow integers. Integration role: ensures Clang recognizes a very specific ABI-relevant aggregate shape before enabling any malloc-like reasoning for it. Study note: accepted layouts are flexible about field order and pointer-count member names, but not about count type category/width.
