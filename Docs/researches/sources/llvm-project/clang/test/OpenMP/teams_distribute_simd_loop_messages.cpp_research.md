# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_loop_messages.cpp

Source group: `group-006010-8b57ee35119d`
Grouped report: `Docs/researches/groups/group-006010-8b57ee35119d_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_loop_messages.cpp`
- Purpose: Frontend canonical-loop and region-semantics test for `teams distribute simd`, covering loop form validation, iterator support, OpenMP 4.5 vs 5.x differences, and forbidden control flow/exception behavior inside the combined region.
- Important symbols/configuration: `test_iteration_spaces()` is the main canonical-form matrix. `GoodIter`, `Iter0`, and `Iter1` model valid and invalid iterator categories/operators. Templates `TC` and `dotest_gt` force compile-time step-direction reasoning with instantiated iterator types. `test_loop_break`, `test_loop_eh`, `test_loop_firstprivate_lastprivate`, `test_ordered`, and `test_nowait` cover region restrictions and clause validity. `RUN:` lines use separate verify prefixes `omp4` and `omp5`.
- Dependencies: Uses Clang `-verify` plus OpenMP version gating. Depends on C++ semantic analysis of operators/constructors and OpenMP loop canonicalization rules; no runtime expectations.
- Integration role: Protects several frontend contracts:
  - what counts as a canonical `for` loop initializer/condition/increment;
  - allowed loop variable types, including random-access iterators;
  - direction consistency between comparison and increment step;
  - predetermined data-sharing for loop iteration variables;
  - prohibitions on `break`, `try`/`throw`, `return`, `ordered`, and duplicate/invalid `nowait`.
- Risks: This file is broad and sensitive to any canonical-loop diagnostic refactor. Iterator tests are especially brittle because operator-overload resolution notes are part of the expected output. Version-dependent differences (`!=` allowed in newer OpenMP) also make maintenance easy to regress.
- Study notes:
  - The file explicitly distinguishes OpenMP 4.x and 5.x condition rules: `!=` is rejected in `omp4` but allowed in `omp5`.
  - `GoodIter` is treated as random access, but the test still expects mapping warnings because it is not trivially copyable.
  - Several loops are “accepted but dubious” to pin current canonicalization limits, such as invariant-analysis gaps around expressions like `ii = ii + ii`.
  - The nested-loop/collapse case with `globalii` and `threadprivate(sii)` shows the interaction between loop-variable predetermination and thread-local storage restrictions.
