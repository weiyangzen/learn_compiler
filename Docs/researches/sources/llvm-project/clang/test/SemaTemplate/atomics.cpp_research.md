# Research: sources/llvm-project/clang/test/SemaTemplate/atomics.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/atomics.cpp`
Small regression file for template use of GCC/Clang atomic builtins. `f(T*)` wraps `__sync_add_and_fetch`, `PR11320::g` uses compare-and-swap, and `fetchAdd<Order>` proves a value-dependent memory-order integer is accepted by `__atomic_fetch_add`. Integration role is builtin semantic checking under dependent types and NTTP arguments.
