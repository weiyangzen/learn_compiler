# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_loop_messages.cpp

Source group: `group-005995-10f55ed527c9`
Grouped report: `Docs/researches/groups/group-005995-10f55ed527c9_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_loop_messages.cpp`
- Purpose: canonical-loop and control-flow diagnostic test for `teams distribute parallel for`, covering integer loops, iterator loops, template-dependent steps, `break`/`return`/EH behavior, and clause interactions on the induction variable.
- Configuration: tested under OpenMP 4.5 and newer mode (`omp4`/`omp5` prefixes), and under `-fopenmp` plus `-fopenmp-simd`. The version split matters mainly for canonical condition acceptance, especially `!=` and `order(...)`-style rule changes elsewhere.
- Important symbols: simple class `S`, threadprivate `sii`, custom iterator types `Iter0`, `Iter1`, `GoodIter`, template `TC<IT,ST>`, and `dotest_gt`. `GoodIter` models a random-access iterator sufficiently for canonical-loop analysis, while `Iter0/Iter1` deliberately miss pieces to trigger subtraction/step failures.
- Dependencies/integration: targets Clang’s OpenMP loop canonicalization and iteration-count computation, including overload resolution for iterator arithmetic and step-direction reasoning. It also checks interaction with general C++ semantics like warnings for non-trivially-copyable iterator types in target regions.
- Main expectations: only canonical init/cond/inc forms are accepted; step type and direction must match loop relation; induction vars cannot be `firstprivate` or threadprivate; range-for is rejected here; non-trivial iterators may parse but warn for mapping; `break` is illegal in the OpenMP loop body while nested-loop `break` is fine; `return` from the region is rejected.
- Risks/study notes: this is a dense map of edge cases in OpenMP loop analysis. Template instantiations intentionally produce deferred diagnostics, so failures can shift if iterator trait handling or constant-expression step reasoning changes. Good file for understanding where Sema stops at syntax versus where it evaluates step monotonicity.
