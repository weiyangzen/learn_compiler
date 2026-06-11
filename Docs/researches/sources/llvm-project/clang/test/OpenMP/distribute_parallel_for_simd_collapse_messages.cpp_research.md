# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_collapse_messages.cpp

Source group: `group-005858-8a4829a3df9c`
Grouped report: `Docs/researches/groups/group-005858-8a4829a3df9c_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_collapse_messages.cpp`
Purpose: negative parser/semantic test for the OpenMP `collapse` clause on `#pragma omp distribute parallel for simd`, exercised under both `-fopenmp` and `-fopenmp-simd`, and across pre-C++11/C++11 modes. It verifies exact diagnostics for malformed syntax, non-constant expressions, non-positive values, duplicate clauses, wrong symbol kinds, and mismatched loop depth.

Important symbols/configuration: `foo()` and `foobool(int)` are minimal helpers to trigger statement-vs-loop and non-ICE cases. `tmain<T,S,N,ST>` is the main template driver; template parameters let the test instantiate positive and negative constant-expression scenarios such as `collapse(N)` with `N=-1` and `collapse(ST)` with `ST=-2`. `S1` and template parameter `S` are used to confirm type names are rejected as values. `#if __cplusplus <= 199711L` splits expected diagnostics where `argv[1]=2` is not an acceptable integral constant expression and wording differs by language mode.

Dependencies: depends on Clang’s `-verify` harness and OpenMP front-end semantics for combined `target` + `teams` + `distribute parallel for simd`. The file also depends on template instantiation notes being emitted for delayed diagnostics.

Integration role: this is a front-end regression test for clause parsing and semantic validation, not runtime behavior. It protects diagnostic stability for `collapse` handling in a combined directive where loop-count requirements are enforced after clause evaluation.

Risks: diagnostic wording is intentionally brittle; parser wording changes, note-count changes, or altered constant-expression rules can break the test. The file also mixes parse errors with semantic errors in one sequence, so small recovery changes may shift later expected diagnostics.

Study notes: pay attention to the distinction between clause argument validation and subsequent loop-nest validation. Several cases intentionally produce both a clause diagnostic and an “expected N for loops” note/error, showing that Clang carries the `collapse` value forward even after partial recovery.
