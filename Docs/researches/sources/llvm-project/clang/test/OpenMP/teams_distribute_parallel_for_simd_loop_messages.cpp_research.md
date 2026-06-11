# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_loop_messages.cpp

Source group: `group-006003-f7bf96d33c59`
Grouped report: `Docs/researches/groups/group-006003-f7bf96d33c59_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_loop_messages.cpp`
Purpose: broad canonical-loop-form and control-flow diagnostic suite for `teams distribute parallel for simd`, including iterator-based loops, step-direction checks, clause conflicts on loop vars, and forbidden control flow in SIMD regions.

Important symbols/configuration:
- `RUN:` lines split OpenMP 4.5 (`omp4`) vs newer (`omp5`) because accepted loop conditions differ, notably `!=`.
- `test_iteration_spaces()` covers canonical induction-variable rules for integers, chars, pointers, references, invalid floating induction vars, malformed init/cond/inc clauses, signedness/step-direction mismatches, and `collapse(2)`.
- `sii` is `threadprivate`; use in loop control verifies predetermined-linear restrictions.
- Custom iterator types `Iter0`, `Iter1`, `GoodIter` plus minimal `std::iterator_traits` model Clang’s random-access-iterator acceptance path and failure modes when iteration count cannot be computed.
- Template cases `TC<IT, ST>` and `dotest_gt` force compile-time step-direction reasoning under instantiation.
- `test_loop_break`, `test_loop_eh`, `test_loop_firstprivate_lastprivate`, `test_ordered`, `test_nowait` cover forbidden `break`, `try`/`throw`/`return`, conflicting data-sharing clauses, and unsupported clauses.

Dependencies:
- Clang OpenMP canonical-loop analysis, iterator arithmetic/type checking, exception/control-flow restrictions for SIMD, and `-verify` tagged diagnostics.

Integration role:
- This is the most comprehensive loop-shape regression file in the subset, validating the front end’s normalization rules before codegen.
- It also checks interaction between general C++ constructs and OpenMP-specific structural constraints.

Risks:
- Dense multi-diagnostic expectations make the file sensitive to small changes in canonical-loop analysis order.
- Iterator warnings about non-trivially-copyable mapping depend on target/OpenMP mapping policy and wording.

Study notes:
- The file shows Clang distinguishes “syntactically canonical” from “provably monotonic in the required direction”.
- The iterator section is especially valuable for understanding how OpenMP loop analysis reuses C++ operator lookup to derive iteration space.
