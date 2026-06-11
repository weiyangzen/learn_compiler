# Research: sources/llvm-project/clang/test/CodeGen/avr/argument.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/avr/argument.c`
Purpose: detailed ABI test for AVR versus avrtiny argument passing, especially register exhaustion, varargs, struct-by-value, hidden sret pointers, and sign extension. Key symbols are `foo0`..`foob` and structs `s15`, `s32`, `s8_t`. Integration is target calling convention conformance; risk is high because these checks encode register-allocation policy differences between AVR subtargets.
