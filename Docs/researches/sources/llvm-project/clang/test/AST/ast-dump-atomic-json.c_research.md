# Research: sources/llvm-project/clang/test/AST/ast-dump-atomic-json.c

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-atomic-json.c`
Purpose: validates JSON AST output for `AtomicExpr`, specifically `__atomic_load_n`. `foo(int *ptr)` provides a minimal case, and checks intentionally avoid exact platform-dependent structure beyond node kind, result type, builtin name, operand cast, and memory-order literal `5` (`__ATOMIC_SEQ_CST`). Integration is JSON dumper coverage for atomic builtins; risk is portability, which the test mitigates with loose matching.
