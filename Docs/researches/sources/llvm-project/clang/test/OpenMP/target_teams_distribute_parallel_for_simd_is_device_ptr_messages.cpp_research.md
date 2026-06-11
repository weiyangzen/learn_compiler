# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_is_device_ptr_messages.cpp

Source group: `group-005960-2a8340331220`
Grouped report: `Docs/researches/groups/group-005960-2a8340331220_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_is_device_ptr_messages.cpp`
Purpose: negative semantic test for `is_device_ptr` on `target teams distribute parallel for simd`, covering syntax, operand type restrictions, and clause-conflict rules. It is the diagnostic counterpart to the AST-print test.

Important symbols/configuration: `SA::func`, templated `tmain<T, I>`, and `main` each enumerate bad and good clause uses. `RUN:` lines execute both default OpenMP mode and OpenMP 4.5-specific mode (`omp4`), again for `-fopenmp` and `-fopenmp-simd`. The expected diagnostics check missing parentheses, empty clauses, undeclared identifiers, non-pointer/non-array operands (`i`, `j`, `d`, object types `e`, `g`), accepted operands (`k`, `z`, `aa`, `raa`, `h`, `rh`, `da`), and interaction failures with `map`, `firstprivate`, and `private` on `ps`.

Dependencies/integration role: this guards OpenMP Sema rules in Clang for clause legality and cross-clause exclusivity. The template instantiation note on `return tmain<int, 3>(argc);` ensures dependent cases surface the same diagnostics during instantiation, not only in non-template parsing.

Risks: clause interaction diagnostics are order-sensitive here (`map(ps) is_device_ptr(ps)` vs `is_device_ptr(ps) map(ps)`), so internal Sema refactors may change which site gets the primary error or note. Some expectations are version-gated (`omp4-error`) for `firstprivate`/`private` conflicts, so spec-version handling must stay aligned with the test annotations.

Study notes: the central rule set is “`is_device_ptr` requires pointer/array/reference-to-pointer/reference-to-array operands” and “a variable in `is_device_ptr` cannot also be treated as mapped/private/firstprivate in conflicting ways on the same construct.”
