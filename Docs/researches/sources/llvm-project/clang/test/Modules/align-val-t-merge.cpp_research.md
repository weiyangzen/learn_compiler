# Research: sources/llvm-project/clang/test/Modules/align-val-t-merge.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/align-val-t-merge.cpp`
Purpose: regression for merging implicitly created `std::align_val_t` with an explicit module definition after virtual-dtor-triggered `DeclareGlobalNewDelete`. Role: fixes type mismatch in `__builtin_operator_delete` when module and implicit declarations diverge. Risks/study notes: strong AST merge / deserialization bug reproducer; actual logic is just enough to force operator delete resolution.
