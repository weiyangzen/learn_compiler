# Research: sources/llvm-project/clang/test/Sema/attr-musttail.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-musttail.c`
Purpose: ensures `musttail` in C rejects old-style non-prototype caller/callee functions. Important symbols are `NotAProtoType`, `ProtoType`, and notes suggesting `void` parameter lists; integration role is tail-call correctness enforcement in Sema before IR generation, and the main study point is that prototype-ness is treated as a hard prerequisite.
