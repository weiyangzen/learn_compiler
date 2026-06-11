# Research: sources/llvm-project/clang/test/AST/ByteCode/depth-limit.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/depth-limit.cpp`
Purpose-built recursion-depth test using `-fconstexpr-depth=100`. `f(int)` recurses until division by zero at depth 100, and the expected output verifies capped backtrace notes (`skipping 90 calls`) for both interpreters; this file’s integration role is guarding diagnostic truncation and depth-limit enforcement, not semantic correctness of the arithmetic.
