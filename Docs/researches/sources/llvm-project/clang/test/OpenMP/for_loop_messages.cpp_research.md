# Research: sources/llvm-project/clang/test/OpenMP/for_loop_messages.cpp

Source group: `group-005870-ee74b541fdae`
Grouped report: `Docs/researches/groups/group-005870-ee74b541fdae_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_loop_messages.cpp`
- Purpose: large negative test suite for canonical OpenMP `for` loop form, iterator support, control-flow restrictions, nesting rules, and version differences between OpenMP 4.x and 5.x.
- Important symbols/configuration: scalar loop examples in `test_iteration_spaces`, iterator model types `Iter0`/`Iter1`/`GoodIter`/`GoodIter1`, templated `TC`/`dotest_gt`, threadprivate `sii`, named-loop tests via `-fnamed-loops`, and many `omp4`/`omp5` verifier splits.
- Dependencies: Clang OpenMP canonical-loop analysis, C++ overload resolution for iterators, exception/control-flow diagnostics, and parser support for range-for rejection in OpenMP 4.5.
- Integration role: central Sema coverage for accepted loop variables, canonical init/cond/inc forms, sign-consistent step direction, collapse/non-rectangular nest analysis, iterator arithmetic requirements, forbidden `break`/`return`, and data-sharing conflicts on the loop variable.
- Risks: extremely broad and therefore sensitive to diagnostic rewording, iterator semantic changes, and OpenMP canonical-loop rule updates; failures can be hard to localize because many concepts are mixed together.
- Study notes: treat this as the reference map for canonical-loop rules. The iterator half is especially valuable because it shows the exact minimal operator set Clang expects for random-access iterator loops.
