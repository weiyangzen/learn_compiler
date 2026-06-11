# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cvtnt.c

Source group: `group-005127-582afc17b951`
Grouped report: `Docs/researches/groups/group-005127-582afc17b951_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cvtnt.c`
- Purpose: targeted CodeGen test for `svcvtnt_bf16_f32_{x,m}`, the narrowing convert from `f32` to `bf16`.
- Important symbols/config:
  - Requires `+bf16` in addition to `+sve`; all `RUN:` lines use `-fclang-abi-compat=latest`.
  - Uses the same `MODE_ATTR` and `SVE_ACLE_FUNC` pattern as other SVE tests.
- Dependencies:
  - `arm_sve.h`
  - LLVM intrinsic `llvm.aarch64.sve.fcvtnt.bf16f32.v2`
  - Predicate conversion through `llvm.aarch64.sve.convert.from.svbool.nxv4i1`
- Integration role:
  - Confirms Clang routes both `_x` and `_m` front-end spellings to the `fcvtnt` intrinsic with the existing `even` `svbfloat16_t` accumulator passed through.
  - Also validates C++ mangled entry points and overloaded-form spellings.
- Risks:
  - Coverage is intentionally narrow: only `bf16 <- f32`, only `_x` and `_m`, and only one intrinsic family.
  - `_x` and `_m` lower identically here, so this test would not catch a front-end semantic distinction if one were expected elsewhere.
- Study notes:
  - `fcvtnt` differs from ordinary `cvt` tests because it merges into an existing `svbfloat16_t` result rather than starting from zero/undef/inactive-policy material.
