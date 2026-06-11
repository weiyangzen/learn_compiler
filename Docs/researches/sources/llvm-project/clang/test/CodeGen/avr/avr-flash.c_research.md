# Research: sources/llvm-project/clang/test/CodeGen/avr/avr-flash.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/avr/avr-flash.c`
Purpose: negative semantic test that `__flash*` variables must be `const`. The single function `foo` declares several illegal statics in flash address spaces and expects errors. Integration is target-address-space semantic enforcement before codegen.
