# Research: sources/llvm-project/clang/test/OpenMP/for_simd_loop_messages.cpp

Source group: `group-005872-e7e3e4943a18`
Grouped report: `Docs/researches/groups/group-005872-e7e3e4943a18_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_simd_loop_messages.cpp`
Purpose: extensive canonical-loop and region-rule diagnostics for `omp for simd`, covering legal induction forms, iterators, collapsed loops, control-flow restrictions, EH restrictions, and clause conflicts on loop variables.

Important symbols/configuration: `RUN:` lines split OpenMP 4.5 vs 5.x because canonical conditions differ (`!=` accepted in 5.x). `test_iteration_spaces`, iterator helper classes (`Iter0`, `Iter1`, `GoodIter`), templates `TC` and `dotest_gt`, plus `test_loop_break`, `test_loop_eh`, `test_ordered`, and `test_nowait` each target a different rule cluster.

Dependencies: canonical-loop analysis, C++ iterator/operator lookup, template instantiation, OpenMP region semantics, and `-verify`. Threadprivate globals `sii` and `globalii` test predetermined data-sharing in loop variables.

Integration role: this is the main front-end legality suite for `for simd` loops themselves, not individual clauses. It validates induction variable type/category, init/cond/inc canonical forms, monotonic direction inference, iterator arithmetic requirements, illegal control transfers (`break`, `return`, `goto`, `throw`, `try`), and clause duplication like `ordered`/`nowait`.

Risks: canonical-loop diagnostics are among the most sensitive Sema paths; small inference changes alter many messages. Iterator tests also rely on overload resolution note stacks, which are notoriously unstable.

Study notes: read in layers: scalar loops first, then iterator loops, then region-control restrictions. The file also highlights OpenMP’s distinction between errors in the associated loop and separate allowances inside nested ordinary loops or switches.
