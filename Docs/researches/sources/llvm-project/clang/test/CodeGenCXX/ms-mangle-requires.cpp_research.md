# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-mangle-requires.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-mangle-requires.cpp`
Purpose: verifies MS mangling remains stable for constrained templates and requires-expressions, including lambdas inside constraints. Important symbols are `Regression1::operator<=>`, `foo()`, `Regression2::__to_address`, and `GH147650::f<42>()`. Dependencies/integration: C++20 concepts parsing plus MS ABI mangler. Risks/study notes: this is primarily about mangling survivability as requires-expression AST shapes evolve.
