# Research: sources/llvm-project/clang/test/Sema/MicrosoftCompatibility-x64.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/MicrosoftCompatibility-x64.c`
Purpose: verifies that x64 treats MS calling conventions as equivalent for redeclaration purposes. Key symbols are `f`, `func_std`, `func_this`, and `func_fast`. Role: ABI-compatibility test, not codegen; the no-diagnostics expectation is the core behavior.
