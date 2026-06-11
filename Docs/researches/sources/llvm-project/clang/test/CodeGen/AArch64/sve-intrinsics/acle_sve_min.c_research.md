# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_min.c

Source group: `group-005134-53a5cc52091e`
Grouped report: `Docs/researches/groups/group-005134-53a5cc52091e_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_min.c`
- Purpose: mirror of `acle_sve_max.c` for `svmin*` intrinsics, covering signed/unsigned integer and floating-point minimum operations, predication modes, and scalar `_n_` forms.
- Important symbols/config:
  - Same `MODE_ATTR`, `SVE_ACLE_FUNC`, and `RUN:` matrix.
  - Expected intrinsics are `smin`, `umin`, `fmin`, plus `.u` variants for `_x`.
- Dependencies:
  - `arm_sve.h`, LLVM AArch64 SVE min intrinsics, `FileCheck`, `opt`.
- Integration role: regression coverage for frontend lowering of all main ACLE minimum forms under SVE, including SME-streaming-compatible parsing.
- Risks:
  - Same structural risk as `max.c`: strong syntactic coverage, weak semantic coverage.
  - The `_x` tests again rely on LLVM’s undefined-inactive-lane intrinsics, which can be non-obvious.
- Study notes:
  - `_z` tests are useful for recognizing explicit zeroing before min operations.
  - `_n_` tests show scalar splatting and are a good template for how Clang represents scalar-vector ACLE builtins in IR.
  - Floating min here is plain `fmin`; NaN-number variants are isolated in `minnm`.
