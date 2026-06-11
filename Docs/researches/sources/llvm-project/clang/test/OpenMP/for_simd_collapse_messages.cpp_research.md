# Research: sources/llvm-project/clang/test/OpenMP/for_simd_collapse_messages.cpp

Source group: `group-005872-e7e3e4943a18`
Grouped report: `Docs/researches/groups/group-005872-e7e3e4943a18_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_simd_collapse_messages.cpp`
Purpose: negative diagnostics for `collapse(...)` on `omp for simd`, including syntax, constant-expression rules, duplicate clauses, representability, and required number of nested loops.

Important symbols/configuration: `tmain<T,S,N,ST>` supplies dependent expressions and invalid compile-time values; `main` mirrors concrete cases. The file deliberately pairs `collapse(n)` with too few loops to verify the “expected N for loops” diagnostic and associated notes.

Dependencies: OpenMP clause parser, constant-expression evaluation, template instantiation, and loop-nest analysis. `-verify` is run across C++98/C++11 and simd/full OpenMP modes.

Integration role: guards both parse-time and structural validation for `collapse`, ensuring the compiler records the requested depth and later enforces that the following statement provides enough perfectly nested `for` loops.

Risks: these diagnostics depend on parser recovery plus later loop analysis, so error ordering can change if either phase is refactored. C++98/C++11 differences around ICE diagnostics are explicitly encoded.

Study notes: unlike many clause tests, `collapse` has a second semantic phase after parsing: verifying actual nest depth. The repeated “as specified in `collapse` clause” notes are what tie the clause to downstream loop-structure errors.
