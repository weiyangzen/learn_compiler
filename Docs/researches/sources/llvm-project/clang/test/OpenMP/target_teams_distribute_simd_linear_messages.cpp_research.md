# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_linear_messages.cpp

Source group: `group-005967-1ce07601b355`
Grouped report: `Docs/researches/groups/group-005967-1ce07601b355_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_linear_messages.cpp`

- Purpose: diagnostic coverage for `linear(...)` on `target teams distribute simd`, especially the distribute-specific rule that only loop iteration variables may appear.
- Configuration: runs under `-fopenmp` and `-fopenmp-simd`; extra `omp52` verify prefix enables OpenMP 5.2-specific diagnostics.
- Important symbols:
  - Allocator handle declarations support malformed `allocate(...)` syntax tests adjacent to `linear(...)`.
  - `B`, `X::x`, `z`, `C1`, `C2` stress parsing of scope resolution, nested-name specifiers, and colon ambiguity.
  - `test_template` and `test_warn` cover type constraints and zero-step warnings in templates.
  - `S1`..`S5`, plus threadprivate `h` and namespace-imported `C::x`, mirror object/thread-local restrictions.
- Coverage highlights:
  - Parser errors for missing clause parentheses and malformed lists.
  - Semantic rejection of non-loop variables, non-variable expressions, incomplete types, non-integral/non-pointer linear items, and threadprivate variables.
  - Warning path for uninitialized linear step (`step_sz`) and zero linear step (`LEN == 0`).
  - Template-instantiation notes ensure these diagnostics survive substitution.
- Dependencies/integration role: exercises OpenMP clause parsing plus Sema’s distribute-loop rule enforcement, type checking for linear steps/items, and general C++ name lookup in pragma contexts.
- Risks:
  - Colon-heavy cases intentionally mix OpenMP syntax with C++ scope resolution; parser changes can shift which diagnostic fires first.
  - Some tests expect multiple simultaneous errors on one clause, so ordering instability can matter.
  - The warning on zero step is policy-sensitive and could change with future wording.
- Study notes: `test_linear_colons()` is the best compact summary of parser ambiguity handling; `foomain` vs `main` shows the same rules in templated and non-templated contexts.
