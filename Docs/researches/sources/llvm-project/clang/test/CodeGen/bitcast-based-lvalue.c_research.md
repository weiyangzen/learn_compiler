# Research: sources/llvm-project/clang/test/CodeGen/bitcast-based-lvalue.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/bitcast-based-lvalue.c`
Purpose: verifies `__builtin_bit_cast` from a function pointer to `long` produces the expected `ptrtoint`-style constant flow in IR. The sole symbol is `fn`. Integration is builtin lowering for constant-expression-like pointer reinterpretation; low complexity.
