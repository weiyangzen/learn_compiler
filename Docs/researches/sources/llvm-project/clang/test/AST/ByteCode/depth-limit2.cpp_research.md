# Research: sources/llvm-project/clang/test/AST/ByteCode/depth-limit2.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/depth-limit2.cpp`
Smaller depth-limit regression with `-fconstexpr-depth=2` and a short `bar -> foo -> func` call chain. It verifies that exceeding the configured depth is diagnosed at `func()` and that call-site notes are threaded correctly through `foo()` and `bar()`, making it a focused backtrace-format test.
