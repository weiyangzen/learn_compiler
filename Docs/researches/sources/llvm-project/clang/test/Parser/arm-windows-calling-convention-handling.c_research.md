# Research: sources/llvm-project/clang/test/Parser/arm-windows-calling-convention-handling.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/arm-windows-calling-convention-handling.c`
Purpose: parser/ABI acceptance test that ARM Windows targets accept `__cdecl` and `__stdcall` spellings without diagnostics. The bodies are trivial arithmetic to keep the focus on declarations. Integration role is target-specific calling-convention parsing.
