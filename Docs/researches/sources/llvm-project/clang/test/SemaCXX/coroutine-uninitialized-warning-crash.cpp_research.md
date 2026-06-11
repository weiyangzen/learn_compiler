# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-uninitialized-warning-crash.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-uninitialized-warning-crash.cpp`
Purpose: regression that `-Wuninitialized` analysis does not crash on coroutines containing `co_return`, `co_yield`, and `co_await`, including a template parameterized awaitable. The file expects no diagnostics and exists for analyzer/CFG robustness. Integration role is warning-pass stability over coroutine lowering artifacts.
