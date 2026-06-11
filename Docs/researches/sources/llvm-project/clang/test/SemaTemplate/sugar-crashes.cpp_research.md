# Research: sources/llvm-project/clang/test/SemaTemplate/sugar-crashes.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/sugar-crashes.cpp`
Minimal no-diagnostic regression around template sugar and constructor template substitution. `StringPiece(T str)` constrained by `decltype(T())` is constructed from `S{}` through `const auto s`, ensuring Clang does not crash when preserving sugared types. Integration role is stability in dependent constructor deduction/substitution.
