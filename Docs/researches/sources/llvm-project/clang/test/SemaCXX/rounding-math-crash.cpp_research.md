# Research: sources/llvm-project/clang/test/SemaCXX/rounding-math-crash.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/rounding-math-crash.cpp`
Reduced crash test for dependent-name parsing under `-frounding-math`. The malformed `template <class b> b::a() {}` line is expected to emit both a missing-`typename` extension warning and a parse error, with no assertion. Integration role is parser robustness when floating-point evaluation mode is enabled, though the content itself is unrelated to arithmetic.
