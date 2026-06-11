# Research: sources/llvm-project/clang/test/CodeGen/avr/builtin-function-start.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/avr/builtin-function-start.c`
Purpose: checks `__builtin_function_start` on AVR, where function pointers live in program memory and the builtin result must be address-space-cast correctly. Symbols are `a` and global `e`. Integration is target-specific function-pointer constant formation; ABI-sensitive despite small size.
