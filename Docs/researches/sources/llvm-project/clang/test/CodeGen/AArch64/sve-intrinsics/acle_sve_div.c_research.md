# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_div.c

Source group: `group-005127-582afc17b951`
Grouped report: `Docs/researches/groups/group-005127-582afc17b951_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_div.c`
- Purpose: CodeGen coverage for `svdiv` and `svdiv_n` across signed/unsigned integers and floating-point element types, with `_z/_m/_x` policies.
- Important symbols/config:
  - Same shared test harness macros as the other files.
  - Includes vector-vector and vector-scalar (`_n_`) forms.
- Dependencies:
  - `arm_sve.h`
  - IR intrinsics `llvm.aarch64.sve.sdiv*`, `udiv*`, `fdiv*`, plus `.u` suffixed variants for `_x` forms.
  - Scalar forms rely on explicit broadcast in IR via `insertelement` + `shufflevector`.
- Integration role:
  - Validates that `_z` zeroes inactive lanes before division via `select`, `_m` uses the original vector directly, and `_x` lowers to the “unpredicated-inactive” `.u` intrinsic variants.
  - Confirms scalar ACLE helpers become vector splats before intrinsic invocation.
- Risks:
  - Division-by-zero behavior is not functionally exercised; this is structural IR testing only.
  - `_x` path differences are subtle and backend-name sensitive (`sdiv.u`, `udiv.u`, `fdiv.u`), so renames would break checks broadly.
  - No immediate tests for narrower integer widths here; coverage is focused on 32/64-bit ints and `f16/f32/f64`.
- Study notes:
  - `_z` integer and float forms show the same masking pattern: predicate conversion, lane select, then intrinsic call.
  - Useful example of how ACLE scalar overloads are represented in LLVM IR without special scalar intrinsics.
