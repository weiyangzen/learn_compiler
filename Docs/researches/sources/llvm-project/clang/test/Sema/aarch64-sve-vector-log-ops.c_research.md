# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-vector-log-ops.c

Source group: `group-006045-dde132916c0c`
Grouped report: `Docs/researches/groups/group-006045-dde132916c0c_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-log-ops.c`

- Purpose: negative sema checks for `__builtin_elementwise_log`, `log10`, and `log2` with SVE vectors.
- Important symbols: `test_log_vv_i8mf8`, `test_log10_vv_i8mf8`, `test_log2_vv_i8mf8`, all using `svfloat32_t`.
- Configuration: same AArch64 `+sve` `clang_cc1 -verify` setup as the exp test.
- Visible rule being locked in: these elementwise log builtins reject SVE `svfloat32_t` with the same “scalar or vector of floating-point types” diagnostic.
- Integration role: complements the exp/trig/pow files by pinning builtin eligibility rules across math builtin families.
- Risks/study notes:
  - This is another case where SVE vectors are not treated as acceptable “vector of floating-point types” by the builtin checker.
  - The copied-style function naming (`i8mf8`) does not describe the actual SVE type under test.
