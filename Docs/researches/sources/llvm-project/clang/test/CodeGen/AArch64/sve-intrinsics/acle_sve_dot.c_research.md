# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_dot.c

Source group: `group-005127-582afc17b951`
Grouped report: `Docs/researches/groups/group-005127-582afc17b951_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_dot.c`
- Purpose: CodeGen test for SVE dot-product intrinsics `svdot`, scalar-splat forms `svdot_n`, and lane-indexed forms `svdot_lane`.
- Important symbols/config:
  - Covers signed and unsigned accumulators:
    - `s32/u32` accumulate from `i8`/`u8`
    - `s64/u64` accumulate from `i16`/`u16`
  - Lane tests use fixed immediates embedded in the expected intrinsic call.
- Dependencies:
  - `arm_sve.h`
  - IR intrinsics `llvm.aarch64.sve.sdot*`, `udot*`, including `.lane` variants.
  - Scalar `_n` forms again rely on explicit splat generation.
- Integration role:
  - Confirms Clang maps ACLE dot-product spellings to the correct signed/unsigned intrinsic family and accumulator width.
  - Verifies immediate lane arguments are passed as compile-time constants in the IR.
- Risks:
  - Lane-index coverage is spot-check based, not exhaustive; out-of-range diagnostic behavior is not visible here.
  - Dot-product semantics depend heavily on element packing width, so a type mismatch in headers or builtin definitions would be serious but may only surface in a subset of these checks.
- Study notes:
  - This file is compact but useful for seeing three common ACLE lowering patterns side by side: direct vector intrinsic, scalar broadcast form, and immediate-lane form.
  - The accumulator-first calling convention is consistent across all tested variants.
