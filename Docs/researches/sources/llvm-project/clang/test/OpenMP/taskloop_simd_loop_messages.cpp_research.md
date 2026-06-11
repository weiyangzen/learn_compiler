# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_loop_messages.cpp

Source group: `group-005983-9e87d6e8e9e6`
Grouped report: `Docs/researches/groups/group-005983-9e87d6e8e9e6_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_loop_messages.cpp`
- Purpose: Canonical-loop-form diagnostics for `taskloop simd`, including integer loops, iterator loops, break/throw restrictions, and version-specific relational-condition rules.
- Important coverage: loop variable type checks, canonical init/cond/inc forms, step-direction validation, collapse with predetermined data-sharing on iteration vars, threadprivate/register/global iteration vars, C++11 range-for rejection, iterator arithmetic requirements, and structured-block control-flow restrictions.
- Key symbols: `test_iteration_spaces()`, `test_with_random_access_iterator()`, `TC<>`, `dotest_gt`, `test_loop_break()`, `test_loop_eh()`, `test_loop_firstprivate_lastprivate()`; custom iterators (`GoodIter`, `Iter0`, `Iter1`) probe canonicalization on non-integral iteration spaces.
- Dependencies: OpenMP loop canonicalization in Sema plus C++ operator resolution.
- Integration role: Serves as a broad contract for what loop shapes `taskloop simd` accepts before clause processing or codegen.
- Risks/study notes: This file mixes many independent rule families, so changes to canonical-loop analysis, iterator support, or structured-block enforcement can cause wide fallout. It is a primary reference for loop-form legality on `taskloop simd`.
