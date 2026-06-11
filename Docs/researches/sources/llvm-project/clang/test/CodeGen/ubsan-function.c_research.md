# Research: sources/llvm-project/clang/test/CodeGen/ubsan-function.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-function.c`
Purpose: isolates the rule that prototyped function pointers get UBSan function checks while old-style `void (*)()` does not. `call_no_prototype` and `call_prototype` are the full surface; risk is over-checking unprototyped calls.
