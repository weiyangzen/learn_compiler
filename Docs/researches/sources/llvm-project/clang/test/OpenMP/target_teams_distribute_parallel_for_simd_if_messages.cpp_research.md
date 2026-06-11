# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_if_messages.cpp

Source group: `group-005960-2a8340331220`
Grouped report: `Docs/researches/groups/group-005960-2a8340331220_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_if_messages.cpp`
Purpose: negative/compatibility test for parsing and semantic validation of `if` clauses on `#pragma omp target teams distribute parallel for simd`. It exercises both full OpenMP and `-fopenmp-simd`, and splits expectations between OpenMP 4.5 (`omp45`) and 5.1 (`omp51`).

Important symbols/configuration: `foo`, `foobool`, `xxx`, templated `tmain`, and `main` are only scaffolding to host pragma forms. The `RUN:` lines drive `clang_cc1` with `-verify`, `-fopenmp-version=45` for one lane and default newer behavior for another. `expected-error`, `expected-warning`, and version-tagged diagnostics encode acceptance rules for plain `if(expr)`, named modifiers like `if(parallel: argc)` and `if(target: argc)`, duplicate clauses, disallowed modifiers (`distribute`, `simd` in 4.5 cases), malformed syntax, type/value misuse (`S`, `S1`), and uninitialized-condition warnings (`cond` in `xxx`).

Dependencies/integration role: this plugs into Clang’s `lit`/`verify` diagnostics harness and specifically guards the OpenMP parser/sema behavior for the combined `target teams distribute parallel for simd` directive. The template and non-template copies ensure behavior is stable in both dependent and non-dependent contexts.

Risks: the file intentionally duplicates many cases between `tmain` and `main`, so spec changes require synchronized edits in two places. Version-conditioned expectations are fragile around OpenMP modifier rules, especially where 4.5 and 5.1 differ on what second `if` modifier is expected.

Study notes: the key semantic matrix here is “allowed modifier set” plus “only one `if` per modifier kind.” The two explicitly accepted combinations are one `target`-modified `if` plus one `parallel`-modified `if`, in either order.
