# Research: sources/llvm-project/clang/test/SemaCXX/predefined-expr.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/predefined-expr.cpp`
Detailed size/content-shape checks for `__func__`, `__FUNCTION__`, and `__PRETTY_FUNCTION__` in free functions, templates, lambdas, blocks, and `#pragma clang __debug captured` regions. The static assertions lock down exact strings/sizes for Itanium ABI formatting. Integration is predefined-expression synthesis; diagnostics are absent by design but the test is string-format sensitive.
