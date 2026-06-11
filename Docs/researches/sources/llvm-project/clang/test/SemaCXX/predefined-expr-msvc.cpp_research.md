# Research: sources/llvm-project/clang/test/SemaCXX/predefined-expr-msvc.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/predefined-expr-msvc.cpp`
No-diagnostics check that `__func__` works in templated C++17 code, including with `-fms-extensions`. `StringRef s = __func__;` is the only behavior. Integration is predefined identifier support under MSVC-compatible parsing.
