# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_is_device_ptr_messages.cpp

Source group: `group-005966-8fbc2a391cef`
Grouped report: `Docs/researches/groups/group-005966-8fbc2a391cef_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_is_device_ptr_messages.cpp`
- Purpose: diagnostic test for `is_device_ptr` on `target teams distribute simd`, covering syntax, accepted operand categories, and interaction with mapping/data-sharing clauses.
- Important symbols: `SA::func()` and templated `tmain<T, I>` mirror the same pointer/reference/array patterns; `S6 *ps` is the main carrier for `map(...)` vs `is_device_ptr(...)` conflicts; extra class/struct declarations mostly support positive/negative type cases.
- Important coverage: missing parentheses, undeclared identifiers, rejection of scalars/references-to-scalars/struct objects, acceptance of pointers, pointer refs, arrays, array refs, arrays of structs, mixed multi-argument validation, and conflicts between `is_device_ptr` and `map`, derived-section mapping, `firstprivate`, or `private`.
- Dependencies/integration: uses versioned `-verify` expectations (`omp4`) to capture older OpenMP diagnostics while still running current default mode; this is front-end semantic coverage for map-state tracking.
- Risks: clause-order-sensitive diagnostics are inherently fragile, and map-related wording can shift when internal “already mapped” bookkeeping changes.
- Study notes: sema treats `is_device_ptr` variables as participating in mapping-state analysis. Mapping the pointer itself vs a section derived from it yields different errors, and OpenMP 4.x specifically rejects overlap with `firstprivate`/`private` on the same variable.
