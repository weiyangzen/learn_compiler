# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_copyin_messages.cpp

Source group: `group-005853-8f99d04f8d08`
Grouped report: `Docs/researches/groups/group-005853-8f99d04f8d08_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_copyin_messages.cpp`
Purpose: negative semantic coverage for `copyin(...)` on `distribute parallel for`, mainly threadprivate eligibility and copy-assignment accessibility.

Important symbols/configuration:
- `S2`/`S3` have public assignment operators; `S4`/`S5` make assignment inaccessible to trigger private-member errors.
- `ST<T>::s`, globals `h/k/l/m`, and namespace `A::x`/`B::x`.
- `#pragma omp threadprivate(h, k, l, m)` and `threadprivate(x)` provide the only legal copyin candidates.
- Template `tmain<T,S,N>` mirrors `main` for dependent-context coverage.

Dependencies/integration role:
- Exercises OpenMP semantic checks that `copyin` names variables, that they are `threadprivate`, and that assignment used for copyin is accessible.
- Uses `-ferror-limit 100` to keep many diagnostics visible in one run.

Risks:
- Semantics depend on C++ access control and threadprivate handling; either subsystem changing can affect expected notes/errors.
- `ST<int>::s` is declared but not defined here; safe because test is compile-only.

Study notes:
- `copyin` rejects expressions/subscripts/types and non-threadprivate variables.
- Threadprivate alone is insufficient if copy assignment is inaccessible.
- Namespace aliasing (`B::x`) is tested to ensure canonical threadprivate tracking.
