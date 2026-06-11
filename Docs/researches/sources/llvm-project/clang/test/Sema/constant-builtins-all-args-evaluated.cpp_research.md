# Research: sources/llvm-project/clang/test/Sema/constant-builtins-all-args-evaluated.cpp

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/constant-builtins-all-args-evaluated.cpp`
Purpose: verifies that both arguments to `__builtin_clzg`/`__builtin_ctzg` are evaluated in constexpr contexts even when the primary operand makes the fallback unnecessary. It uses `++x` side effects and `static_assert`.
Important symbols/config: `test_clzg_0/1`, `test_ctzg_0/1`. Integration role: constrains constexpr evaluation order/side-effect modeling for these builtins. Risks/study notes: this is about semantic evaluation, not final numeric result.
