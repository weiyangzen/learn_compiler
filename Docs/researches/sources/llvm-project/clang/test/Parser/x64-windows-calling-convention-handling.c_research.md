# Research: sources/llvm-project/clang/test/Parser/x64-windows-calling-convention-handling.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/x64-windows-calling-convention-handling.c`
- Purpose: confirms x64 Windows-family targets accept `__cdecl` and `__stdcall` spellings without diagnostics.
- Key details: simple definitions on Win64, MinGW64, and Cygwin64 triples.
- Integration/risk/study notes: calling-convention normalization on ABIs where conventions collapse.
