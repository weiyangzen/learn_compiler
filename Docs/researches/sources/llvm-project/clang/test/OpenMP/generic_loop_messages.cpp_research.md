# Research: sources/llvm-project/clang/test/OpenMP/generic_loop_messages.cpp

Source group: `group-005873-fee7c089cb14`
Grouped report: `Docs/researches/groups/group-005873-fee7c089cb14_research.md`

## `sources/llvm-project/clang/test/OpenMP/generic_loop_messages.cpp`
Purpose: semantic diagnostics for `#pragma omp loop`.

Important symbols/configuration: covers non-loop statements after the directive, illegal close nesting of `barrier`, `masked`, and `ordered` regions inside `loop`, duplicate/invalid `bind`, invalid `bind(teams)` placement under plain `target`, missing loops under `collapse`, invalid `order(foo)`, undeclared variables in `private`/`reduction`, and `lastprivate` restrictions to actual associated iteration variables. Template `templ_test<T,C>` ensures collapse and lastprivate errors survive instantiation.

Dependencies/integration role: checks OpenMP 5.x nesting rules and generic-loop-specific clause semantics in Clang Sema.

Risks/study notes: this file is a concise map of where `omp loop` behaves like a worksharing/loop region versus where it has unique restrictions, especially around `lastprivate` and `bind`.
