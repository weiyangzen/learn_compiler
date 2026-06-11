# Research: sources/llvm-project/clang/test/Parser/ms-anachronism.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/ms-anachronism.c`
- Purpose: Microsoft-extension parsing warning for applying `__cdecl` to a non-function type.
- Key details: anonymous `struct {} __cdecl s;` parses but warns that the convention only applies to function types.
- Integration/risk/study notes: tiny calling-convention placement test.
