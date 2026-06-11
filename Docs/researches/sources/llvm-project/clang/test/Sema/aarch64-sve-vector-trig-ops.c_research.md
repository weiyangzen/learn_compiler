# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-vector-trig-ops.c

Source group: `group-006045-dde132916c0c`
Grouped report: `Docs/researches/groups/group-006045-dde132916c0c_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-trig-ops.c`

- Purpose: negative sema coverage for elementwise trig and hyperbolic builtins with SVE vectors.
- Important symbols: `test_asin_vv_i8mf8`, `test_acos_vv_i8mf8`, `test_atan_vv_i8mf8`, `test_atan2_vv_i8mf8`, `test_sin_vv_i8mf8`, `test_cos_vv_i8mf8`, `test_tan_vv_i8mf8`, `test_sinh_vv_i8mf8`, `test_cosh_vv_i8mf8`, `test_tanh_vv_i8mf8`; all use `svfloat32_t`.
- Configuration: same `clang_cc1 -verify`, AArch64 `+sve`, `-disable-O0-optnone`.
- Visible rule being locked in: these builtins all reject SVE `svfloat32_t` and emit the same first-argument type diagnostic as the exp/log/pow tests.
- Dependencies/integration: binds the SVE frontend behavior consistently across unary and binary math builtins (`atan2` is the only binary case here).
- Risks/study notes:
  - The repeated identical expectation suggests the real value is ensuring broad builtin-family consistency.
  - As in the other builtin files, the function naming scheme does not describe the visible SVE operand type.
