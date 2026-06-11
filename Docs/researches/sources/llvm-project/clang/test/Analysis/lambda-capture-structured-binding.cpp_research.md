# Research: sources/llvm-project/clang/test/Analysis/lambda-capture-structured-binding.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/lambda-capture-structured-binding.cpp`
- Purpose: verifies lambda capture semantics when the captured name originates from structured bindings of arrays, tuple-like objects, and data members.
- Key configuration: C++20, `core` plus `debug.ExprInspection`, `inline-lambdas=true`.
- Important symbols: `clang_analyzer_warnIfReached`, `clang_analyzer_eval`, structured bindings via `auto& [i]` and `auto [i]`, and simple `struct S`.
- Dependencies: simulated C++ headers for `std::pair` and structured binding support.
- Integration role: checks that by-value and by-reference captures of bound names preserve analyzer-visible mutation semantics across inline lambda calls.
- Risks/study notes: every case expects final `i == 6`, so this file is mainly about binding identity propagation rather than diagnostics.
