# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_sqdmulh.c

Source group: `group-005119-10c5050d2673`
Grouped report: `Docs/researches/groups/group-005119-10c5050d2673_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_sqdmulh.c`
Purpose: checks SME2 tuple-vector `svqdmulh` lowering for signed saturating doubling multiply-high operations.

Important symbols/config:
- `#include <arm_sme.h>` with overloaded/non-overloaded `SVE_ACLE_FUNC`.
- Tests both “single” forms (`tuple` + scalar vector) and “multi” forms (`tuple` + tuple).
- Covers signed element widths `s8/s16/s32/s64` and tuple arities `x2` and `x4`.
- Expected IR uses `@llvm.aarch64.sve.sqdmulh{.single}.vgx{2,4}.*`.

Dependencies/integration role:
- Exercises tuple ABI coercion in Clang and correct selection of the SME2/SVE tuple intrinsics in LLVM IR.
- Assembly-only run ensures frontend acceptance beyond IR generation.

Risks/study notes:
- Coverage is intentionally signed-only; that matches the visible intrinsic family.
- Tuple coercion operands (`ZDN_COERCE*`, `ZM_COERCE*`) are the main thing to inspect if ABI packing changes.
