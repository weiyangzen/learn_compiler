# Research: sources/llvm-project/clang/test/OpenMP/distribute_simd_loop_messages.cpp

Source group: `group-005865-91906d70b2f6`
Grouped report: `Docs/researches/groups/group-005865-91906d70b2f6_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_loop_messages.cpp`
Purpose: canonical-loop-form and control-flow diagnostic test for `#pragma omp distribute simd`, including scalar loops, iterator loops, templates, nested loops, and forbidden control-flow/exception constructs.

Important symbols/configuration:
- `test_iteration_spaces()` is the main canonical-form matrix: init/cond/inc validity, type requirements, sign/step consistency, clause conflicts, range-for rejection, and threadprivate iteration variables.
- `GoodIter`, `Iter0`, and `Iter1` model valid random-access iterators, partially-formed iterators, and iterators missing subtraction support.
- Template helpers `TC<IT,ST>` and `dotest_gt` force instantiation-time checking of step direction.
- `test_loop_break()` and `test_loop_eh()` cover structured-block restrictions (`break`, `try`, `throw`, `return`).

Dependencies/integration role:
- Exercises Clang’s OpenMP canonical loop analysis: accepted init forms, allowed relational conditions, increment normalization, and iteration-count computation.
- Uses target/teams nesting so the diagnostics hit the `distribute simd` path specifically, not generic `for` handling.
- Cross-checks OpenMP 4.5 vs 5.x condition rules (`!=` accepted only in newer mode).

Risks:
- Canonical-loop diagnostics are tightly tied to AST shape; even harmless parsing changes can alter which message fires first.
- Iterator cases depend on operator lookup and overload viability notes, making them susceptible to C++ semantic changes.
- Exception/control-flow checks may shift if OpenMP structured-block enforcement is refactored between `distribute` and `simd` layers.

Study notes:
- This file is the best reference for what Clang considers a canonical OpenMP loop in C++.
- Random-access iterator support is explicit: `GoodIter` works because subtraction and iterator traits exist; `Iter1` fails because trip count cannot be computed.
- The threadprivate/global examples show a subtle distinction: a global loop var can be used, but a `threadprivate` iteration variable is rejected because the loop index is predetermined linear/private by the directive.
