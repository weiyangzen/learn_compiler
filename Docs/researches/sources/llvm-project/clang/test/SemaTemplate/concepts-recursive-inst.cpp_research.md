# Research: sources/llvm-project/clang/test/SemaTemplate/concepts-recursive-inst.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/concepts-recursive-inst.cpp`
Regression suite for recursive concept satisfaction and lookup cycles. `GH53213` and `DirectRecursiveCheck` ensure the compiler diagnoses self-dependent constraint checks instead of recursing forever, while other namespaces cover friend-injected functions, conversion operators, ADL, and GCC regression cases where a concept appears to depend on operations that themselves depend on the concept. Integration role is cycle detection in satisfaction/lookup; the key study note is that some failures are “hard” recursive-constraint failures, not ordinary unsatisfied constraints.
