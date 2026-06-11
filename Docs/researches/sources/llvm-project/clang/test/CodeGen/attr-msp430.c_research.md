# Research: sources/llvm-project/clang/test/CodeGen/attr-msp430.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-msp430.c`
Purpose: checks MSP430 interrupt lowering: special calling convention, retention via `llvm.compiler.used`, `noinline`, and `"interrupt"="1"`. The only symbol is `foo` built for `msp430-unknown-unknown`. Integration is ABI-specific function emission; risk is target backend contract changes around interrupt CC or used-list handling.
