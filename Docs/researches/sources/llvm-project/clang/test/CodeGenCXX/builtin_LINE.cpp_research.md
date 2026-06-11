# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin_LINE.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin_LINE.cpp`
- Purpose: validates `__builtin_LINE()` capture points in globals, constexpr/non-constexpr defaults, in-class member initializers, constructors, and ordinary calls.
- Key pieces: `get_line*`, `InClassInit` constructors with tags `Tag1..Tag4`, `get_line_test`, and array initializer `foo()`.
- Integration / risks / study notes: main study point is evaluation-site sensitivity, especially through nested default arguments and default member initializers; very brittle because exact line numbers are part of the oracle.
