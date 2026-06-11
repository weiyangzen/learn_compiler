# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_num_tasks_messages.cpp

Source group: `group-005901-ebd7382feca6`
Grouped report: `Docs/researches/groups/group-005901-ebd7382feca6_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_num_tasks_messages.cpp`
- Purpose: diagnostics for the `num_tasks(...)` clause on `parallel master taskloop`.
- Important symbols/config: templated `tmain`, `main`, helper `foobool`, forward-declared `S1`; tests cover missing parentheses, empty expressions, extra tokens, non-values, duplicate clauses, zero/negative values, and `grainsize` incompatibility.
- Dependencies: OpenMP clause parser/Sema and `-verify`; both `-fopenmp` and `-fopenmp-simd` are exercised.
- Integration role: fixes expected behavior for a scheduler-shaping clause that must parse as a strictly positive integer expression and must not coexist with `grainsize`.
- Risks: mutual-exclusion wording and positivity rules are policy-sensitive; parser recovery around malformed expressions can change warning placement.
- Study notes: compare this with `priority` and other clause-only message tests; they follow the same template to isolate per-clause semantic rules.
