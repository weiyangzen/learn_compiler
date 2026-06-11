# Research: sources/llvm-project/clang/test/CoverageMapping/lambda.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/lambda.cpp`
- Purpose: Verifies lambda bodies get isolated coverage regions and do not leak zero-count tail regions into the enclosing function.
- Important symbols/config: `foo(int)` defines and calls a lambda `[](int x){ return x + 1; }`.
- Dependencies/integration/risk: Small but precise regression around nested function-like bodies.
