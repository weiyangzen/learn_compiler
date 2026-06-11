# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cvt.c

Source group: `group-005127-582afc17b951`
Grouped report: `Docs/researches/groups/group-005127-582afc17b951_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cvt.c`
- Purpose: exhaustive Clang CodeGen regression test for SVE ACLE `svcvt*` conversions between signed/unsigned integer vectors and `f16/f32/f64`, plus float-width-to-float-width conversions.
- Important symbols/config:
  - `MODE_ATTR` expands to `__arm_streaming` under `__ARM_FEATURE_SME`, so the same wrappers are validated for SVE and SME streaming mode parsing/codegen.
  - `SVE_ACLE_FUNC` switches between normal and overloaded ACLE spellings via `SVE_OVERLOADED_FORMS`.
  - `RUN:` lines cover C and C++, overloaded and non-overloaded forms, `+sve` and assembly-only acceptance under `+sme`.
- Dependencies:
  - `#include <arm_sve.h>` for ACLE vector types/intrinsics.
  - LLVM IR intrinsics such as `llvm.aarch64.sve.fcvtzs*`, `fcvtzu*`, `scvtf*`, `ucvtf*`, `fcvt*`, and `convert.from.svbool`.
- Integration role:
  - Verifies Clang lowers each ACLE wrapper to the expected SVE IR intrinsic and applies predicate-shape narrowing correctly (`svbool_t` becomes `nxv8i1`, `nxv4i1`, or `nxv2i1` depending on element width).
  - Confirms `_z/_m/_x` policy semantics:
    - `_z`: inactive lanes get `zeroinitializer`
    - `_m`: inactive lanes preserve the explicit `inactive` operand
    - `_x`: inactive lanes are `undef`
- Risks:
  - The file is auto-generated and very large, so check drift or accidental omission is hard to notice manually.
  - `_x` expectations intentionally encode undefined inactive lanes; misunderstanding that policy would cause false “bugs”.
  - Several conversions use specialized intrinsic names (`i32f16`, `f16i64`, etc.) instead of the more regular `nxv*` naming, so backend naming changes can break many checks.
- Study notes:
  - Good reference for how SVE predicate width tracks destination lane count, not source vector width.
  - Shows that Clang tests both symbol spelling and ABI/mangling stability, not just IR opcode choice.
