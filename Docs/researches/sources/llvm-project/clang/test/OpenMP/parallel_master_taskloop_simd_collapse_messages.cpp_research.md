# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_collapse_messages.cpp

Source group: `group-005903-e9d223d7512c`
Grouped report: `Docs/researches/groups/group-005903-e9d223d7512c_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_collapse_messages.cpp`
- Purpose: negative semantic/parser test for `#pragma omp parallel master taskloop simd collapse(...)` in Clang. It validates diagnostics for malformed syntax, non-constant expressions, non-positive values, duplicate clauses, wrong symbol kinds, and insufficient associated loop nests.
- Important symbols/configuration: `tmain<T,S,N,ST>` is the templated stress harness; `foo`, `foobool`, and forward-declared `S1`/`S` are used to force value-vs-type and constant-expression failures. `RUN:` lines cover `-fopenmp` and `-fopenmp-simd` under default, C++98, and C++11 modes.
- Dependencies: relies on Clang’s `-verify` expected diagnostics machinery and OpenMP clause parsing/semantic analysis. `-Wuninitialized` is enabled because some expressions intentionally use unresolved/uninitialized state.
- Integration role: guards the OpenMP front-end path for the combined `parallel master taskloop simd` directive, especially the rule that `collapse(N)` requires exactly `N` tightly nested `for` loops and an integral constant expression.
- Risks covered: regression risk in parser recovery (`expected ')'`, extra tokens), semantic checks for positivity and consteval-ness, and template-instantiation diagnostic quality (`expected-note` on `tmain` instantiations).
- Study notes: compare the template cases (`collapse(N)`, `collapse(ST)`, ternary expressions) with the concrete `main` cases to see where errors are emitted at parse time versus after template substitution.
