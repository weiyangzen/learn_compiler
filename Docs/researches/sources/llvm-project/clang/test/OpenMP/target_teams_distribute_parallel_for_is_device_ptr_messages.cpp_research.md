# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_is_device_ptr_messages.cpp

Source group: `group-005951-c58928dc9595`
Grouped report: `Docs/researches/groups/group-005951-c58928dc9595_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_is_device_ptr_messages.cpp`
- Purpose: negative/diagnostic test for `is_device_ptr` on `target teams distribute parallel for`, including operand type checking and clause-conflict rules.
- Configuration: C++11 test run under both `-fopenmp` and `-fopenmp-simd`; second run uses `-verify=expected,omp4` with `-fopenmp-version=45` to capture version-specific diagnostics.
- Important symbols: `SA::func`, template `tmain<T, I>`, `main`, helper aggregate types (`ST`, `S6`, etc.), and pointer `ps` used for `map`/`is_device_ptr`/`firstprivate`/`private` conflicts.
- Dependency surface: depends on Clang semantic checks for OpenMP clause operand categories, map entry bookkeeping, pointer-section relationship analysis, and data-sharing conflict detection.
- Integration role: validates accepted operands (`k`, `z`, arrays `aa`, `da`, array references `raa`, `rh`, object arrays `h`/`g` in some contexts) and rejected ones (scalars, references to scalar, class objects `e`/`g`, undeclared identifiers, malformed syntax).
- Risks/edge cases covered: duplicate treatment of the same variable as mapped and device pointer, mapping a pointee section `ps->a` alongside `ps`, and conflicts with `firstprivate` or `private`; template and non-template copies ensure the same semantics after substitution.
- Study notes: there is an intentional distinction between `SA` and template/non-member tests. In `SA`, `g` and `rg` are arrays of `ST` and accepted; in template/main, scalar class objects `S5 g` are rejected. The `omp4-error` annotations show version-gated behavior for `is_device_ptr` combined with `firstprivate`/`private`.
