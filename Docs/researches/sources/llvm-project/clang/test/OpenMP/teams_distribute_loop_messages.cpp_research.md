# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_loop_messages.cpp

Source group: `group-005990-7d18a0504cd5`
Grouped report: `Docs/researches/groups/group-005990-7d18a0504cd5_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_loop_messages.cpp`
- Purpose: semantic coverage for canonical loop-form requirements on `#pragma omp teams distribute`, including integer loops, iterator loops, clause interactions, and prohibited control flow.
- Important symbols/configuration: `test_iteration_spaces()` covers canonical init/cond/inc forms and version-specific condition rules (`omp4` vs `omp5`, especially `!=`). `GoodIter`, `Iter0`, and `Iter1` model acceptable and unacceptable random-access iterator behavior. `TC<IT,ST>` and `dotest_gt` exercise template-dependent step-direction analysis.
- Dependencies: relies on `-verify=expected,omp4` / `omp5`, C++11 iterator/operator overloading, and OpenMP clause handling for `firstprivate`, `private`, `lastprivate`, `collapse`, `ordered`, and `nowait`.
- Integration role: this is a broad parser/Sema safety net for the OpenMP canonical-loop checker on `teams distribute`, including iterator-difference computation, step sign consistency, predetermined data-sharing rules for loop vars, and structured-block restrictions (`break`, `return`).
- Risks: very diagnostic-fragile because many cases produce cascaded parser/type-check/OpenMP errors. Iterator cases also depend on overload resolution notes, so unrelated C++ diagnostic changes can shift failures.
- Study notes: the iterator section is the highest-value part for understanding Clang’s OpenMP loop analysis beyond plain integers. The file also clearly separates “not canonical form” from “canonical but invalid step direction” and from “cannot compute iteration count”.
