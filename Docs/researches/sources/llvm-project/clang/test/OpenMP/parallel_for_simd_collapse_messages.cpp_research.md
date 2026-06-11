# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_simd_collapse_messages.cpp

Source group: `group-005896-29b371248849`
Grouped report: `Docs/researches/groups/group-005896-29b371248849_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_collapse_messages.cpp`
- Purpose: parser/sema diagnostics for `collapse(...)` on `parallel for simd`.
- Important symbols: `tmain<T,S,N,ST>` and `main` cover missing parentheses, non-ICE arguments, non-positive values, duplicate `collapse` clauses, dependent expressions, and mismatch between requested collapse depth and actual loop nest depth.
- Configuration: tested under `-fopenmp` and `-fopenmp-simd` for default, C++98, and C++11 modes; `expected-note` annotations track constant-expression and template-instantiation notes.
- Dependencies/integration: exercises clause parsing, constant-expression checking, and loop-association logic in OpenMP sema.
- Risks: error-count expectations depend on exact recovery behavior; parser changes around malformed nested pragma text can shift note locations.
- Study notes: especially useful for understanding that `collapse(N)` is validated both syntactically and against the number of immediately associated `for` loops.
