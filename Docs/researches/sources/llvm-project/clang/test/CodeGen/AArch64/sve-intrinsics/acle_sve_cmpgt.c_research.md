# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpgt.c

Source group: `group-005125-a1aaf3bf596d`
Grouped report: `Docs/researches/groups/group-005125-a1aaf3bf596d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpgt.c`
- Purpose: Verifies lowering of SVE ACLE `svcmpgt*` greater-than operations for signed, unsigned, floating, scalar-splat, and wide comparison forms.
- Important symbols/configuration: The same `MODE_ATTR` and `SVE_ACLE_FUNC` macros let one source cover streaming-mode declarations plus overloaded/non-overloaded ACLE names; `RUN:` coverage again spans C, C++, `SVE_OVERLOADED_FORMS`, and both `+sve` and `+sme`.
- Dependencies: Uses `<arm_sve.h>` types and expects `llvm.aarch64.sve.cmpgt*` for signed integer comparisons, `cmphi*` for unsigned strict-greater-than, `fcmpgt*` for FP, plus `convert.from/to.svbool` on sub-byte predicate widths and `*.wide` intrinsics for mixed-width comparisons.
- Integration role: This is a direct frontend-to-IR mapping test for strict comparisons, ensuring the builtin resolver chooses the correct signed/unsigned backend opcodes and that scalar `_n_` arguments are expanded into vector splats before comparison.
- Risks and study notes: The main semantic trap is unsigned lowering through `cmphi` rather than `cmpgt`; wide variants confirm a separate intrinsic family exists instead of composing casts plus normal compare; the repeated C++ mangling checks ensure these ACLE builtins remain stable in both language modes.
