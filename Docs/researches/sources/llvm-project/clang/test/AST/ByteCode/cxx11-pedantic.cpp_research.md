# Research: sources/llvm-project/clang/test/AST/ByteCode/cxx11-pedantic.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/cxx11-pedantic.cpp`
Pedantic C++11 regression test focused on what is syntactically accepted but not a valid integral constant expression. Important cases are bit-field widths from non-`constexpr` object `t`, `static_assert(t.n == 42)`, `dynamic_cast` inside a bit-field width, and `new int(4)` in a constant-expression context; the file compares interpreter diagnostics under `-pedantic`, so study it as a narrow check on wording and standard-version boundaries (`until C++20` notes).
