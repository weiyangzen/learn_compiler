# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_grainsize_messages.cpp

Source group: `group-005900-80cea364f828`
Grouped report: `Docs/researches/groups/group-005900-80cea364f828_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_grainsize_messages.cpp`
Purpose: Diagnostic coverage for the `grainsize(...)` clause on `#pragma omp parallel master taskloop`. It verifies syntax checking, expression parsing, duplicate-clause rejection, positive-integer enforcement, name lookup errors, extra-token warnings, and mutual exclusion with `num_tasks`.

Important symbols/configuration: `foo()` and `foobool()` are simple helpers; `S1` and template parameter `S` provide non-value lookup failures; `tmain<T,S>` mirrors `main` so the same clause rules are tested in templates and in ordinary functions. Build configuration includes both `-fopenmp` and `-fopenmp-simd`, with OpenMP default and `-fopenmp-version=51`, plus raised error limits.

Dependencies/integration role: This file targets parser/sema handling of the `grainsize` clause. It depends on Clang’s `-verify` framework and OpenMP clause validation logic, including constant-expression/value-category checking and clause compatibility rules (`grainsize` vs `num_tasks`).

Risks: Like the other messages test, it is wording-sensitive and may need updates if diagnostics are consolidated or reordered. Some examples intentionally rely on parser recovery from malformed syntax, so nearby grammar changes can shift which error is emitted first. The presence of both generic and templated coverage means one frontend change can break multiple expected diagnostics.

Study notes: The accepted-looking cases emphasize that `grainsize` can take general expressions, but the rejected cases show the semantic floor: it must parse as a single expression, denote a value, and evaluate as strictly positive. The `grainsize(argc) num_tasks(argc)` case is the key semantic interaction to remember, since it encodes clause exclusivity rather than pure syntax checking.
