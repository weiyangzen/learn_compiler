# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-value-cxx11.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-value-cxx11.cpp`
C++11-focused `-Wunused-value` regression for unevaluated contexts. It checks that side-effecting scalar expressions inside `noexcept`/`decltype` warn, while user-defined operator cases like `s++` or `s = 5` follow object semantics rather than scalar rules. The volatile-array namespace keeps array-to-pointer decay behavior covered.
