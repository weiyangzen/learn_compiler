# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_private_messages.cpp

Source group: `group-006011-ce5ce9371c37`
Grouped report: `Docs/researches/groups/group-006011-ce5ce9371c37_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_private_messages.cpp`
Purpose: semantic diagnostics for the `private(...)` clause on `teams distribute simd`.

Important symbols/configuration: the file builds a matrix of invalid private candidates: incomplete type (`S1`, `a`), const objects without mutable state (`c`, `ca`, `d`, `da`, `f`), shared static member (`S2::S2s`), classes with inaccessible default constructors (`S4`, `S5`), `threadprivate` variable `h`, non-variable expressions (`argv[1]`, ternary), and malformed `allocate(...)` syntax mixed after `private(argc)`. It also checks interaction rules: `shared(i)` accepted separately, but `firstprivate(i), private(i)` is rejected with a note, and a nested `distribute private(i)` around `target teams distribute simd private(i)` is accepted.

Dependencies/integration role: `clang_cc1 -verify` under both `-fopenmp` and `-fopenmp-simd`. This is semantic-only coverage for data-sharing analysis, constructor accessibility checks, and clause conflict detection.

Risks: like other `verify` tests, it is tied to exact diagnostic wording and notes. The mixed malformed `allocate` sequence is also a parser-recovery stress case, so unrelated recovery changes can alter emitted errors.

Study notes: the visible rule pattern is that `private` requires a named variable that can be default-initialized for each private instance and is not already constrained by constness, thread-local storage, or conflicting data-sharing attributes.
