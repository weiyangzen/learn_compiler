# Research: sources/llvm-project/clang/test/Sema/Inputs/ms-keyword-system-header.h

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/Inputs/ms-keyword-system-header.h`
Purpose: system-header fixture for Microsoft keyword conflict handling. Important symbol is the transparent union `WS` with a field named `__uptr`, which only warns under specific non-system configurations. Role: checks that system headers suppress or alter diagnostics around MS-style reserved keywords.
