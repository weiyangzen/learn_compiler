# Research: sources/llvm-project/clang/test/SemaCXX/weak-init.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/weak-init.cpp`
Constant-evaluation regression proving weak `const` variables are not compile-time constants for `static_assert`, `constexpr`, or file-scope array bounds because their runtime definition may differ. The notes on `W1`/`W3` are the key expected behavior.
