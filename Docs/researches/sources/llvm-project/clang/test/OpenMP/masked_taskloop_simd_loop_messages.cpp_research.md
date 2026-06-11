# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_loop_messages.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_loop_messages.cpp`
Purpose: semantic negative/positive test for `#pragma omp masked taskloop simd` loop canonicalization, iterator support, control-flow restrictions, and version-gated OpenMP 4.5 vs 5.x diagnostics. It drives `clang_cc1` with both `-fopenmp` and `-fopenmp-simd`, plus `-verify=expected,omp4/omp5`.
Important symbols/configuration: `test_iteration_spaces`, custom iterator types (`Iter0`, `Iter1`, `GoodIter`), templates `TC`/`dotest_gt`, `threadprivate(sii)`, and many `expected-error`/`expected-note` annotations keyed to exact parser/Sema messages. It also checks SIMD-region restrictions on `break`, `try`, `throw`, and `return`.
Dependencies/integration: depends on Clang OpenMP Sema canonical-loop analysis, iterator-difference computation, predetermined data-sharing rules, and version-specific condition grammar (`!=` only accepted in newer OpenMP). It also exercises interaction with C++ overload resolution and template instantiation notes.
Risks/study notes: very brittle to wording or spec-interpretation changes; iterator/operator tests are especially sensitive because failures can come from either OpenMP checks or ordinary C++ overload resolution. Useful as the broadest “loop form contract” reference for masked taskloop SIMD.
