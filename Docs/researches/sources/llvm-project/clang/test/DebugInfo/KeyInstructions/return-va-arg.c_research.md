# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/return-va-arg.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/return-va-arg.c`
Purpose: verifies returning a struct fetched via `__builtin_va_arg` emits coherent key-instruction metadata for the memcpy into the return slot and the extracted scalar load used by `ret`. Dependencies are varargs lowering, ABI-specific struct return handling, and FileCheck on the `vaarg.end` block. Risk/study: especially relevant for debug stepping around ABI-expanded returns.
