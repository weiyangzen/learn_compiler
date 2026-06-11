# Research: sources/llvm-project/clang/test/CodeGen/pragma-fp-exc.cpp

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pragma-fp-exc.cpp`
Purpose: focused regression for `#pragma clang fp exceptions(maytrap)` in C++, checking local override of default or strict exception behavior. Important symbol is `func_01`; dependencies are default versus `-ffp-exception-behavior=strict` and constrained FP IR. Integration role: protects scope-local exception-mode lowering; risk is low but metadata-specific.
