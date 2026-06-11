# Research: sources/llvm-project/clang/test/CodeGenCXX/nrvo-noreturn.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/nrvo-noreturn.cpp`
Purpose: compile-only regression for a function that calls a `noreturn` routine before a local NRVO candidate and return statement. Key symbols are `abort()`, `CoinModelLink`, and `CoinModel::firstInQuadraticColumn()`. Dependencies/integration: control-flow analysis around NRVO candidates. Risks/study notes: no checks; success is avoiding crashes/miscompilation in unreachable-return scenarios.
