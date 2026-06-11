# Research: sources/llvm-project/clang/test/CodeGen/avr/avr-unsupported-inline-asm-constraints.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/avr/avr-unsupported-inline-asm-constraints.c`
Purpose: negative counterpart to the supported-constraint test, ensuring bad constraints or out-of-range immediates diagnose correctly. The only function is `foo`. Integration is frontend inline-asm validation; low complexity.
