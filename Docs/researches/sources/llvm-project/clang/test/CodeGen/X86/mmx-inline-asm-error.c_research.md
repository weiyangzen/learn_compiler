# Research: sources/llvm-project/clang/test/CodeGen/X86/mmx-inline-asm-error.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/mmx-inline-asm-error.c`
Purpose: negative test ensuring MMX inline-asm constraint `y` rejects oversized vector operands. Important symbol is `vec256` (`ext_vector_type(8)` of `int`) used with input, output, and read-write asm constraints. Integration role: checks diagnostic wording in normal and OpenMP verify modes. Risk/study note: this is purely frontend validation; no codegen beyond parse/type-check matters.
