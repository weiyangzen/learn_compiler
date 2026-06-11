# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-vector-pow-ops.c

Source group: `group-006045-dde132916c0c`
Grouped report: `Docs/researches/groups/group-006045-dde132916c0c_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-vector-pow-ops.c`

- Purpose: negative sema coverage for `__builtin_elementwise_pow` with two SVE vector operands.
- Important symbols: `test_pow_vv_i8mf8(svfloat32_t v)` returning `__builtin_elementwise_pow(v, v)`.
- Configuration: same `clang_cc1 -verify`, AArch64, `+sve`, `-disable-O0-optnone`.
- Visible rule being locked in: even with both operands `svfloat32_t`, the builtin rejects the call and reports the first argument as not being an accepted scalar/vector floating-point type.
- Dependencies/integration: uses `<arm_sve.h>` only for the typedef; exercises builtin semantic validation rather than target lowering.
- Risks/study notes:
  - This single-case test is narrow but strategically useful because `pow` is binary and checks that rejection happens before any type-pair matching.
  - Naming again looks inconsistent with the actual parameter type.
