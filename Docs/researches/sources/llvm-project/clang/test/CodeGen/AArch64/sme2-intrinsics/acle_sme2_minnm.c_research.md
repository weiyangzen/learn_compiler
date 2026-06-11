# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_minnm.c

Source group: `group-005117-1711a3523ccd`
Grouped report: `Docs/researches/groups/group-005117-1711a3523ccd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_minnm.c`
Purpose: CodeGen test for SME2 floating-point `svminnm` intrinsics, validating lowering to “minimum number” LLVM intrinsics.

Important symbols/configuration: Uses `arm_sme.h`, `SVE_ACLE_FUNC`, `__arm_streaming`, and RUN lines with `+sme +sme2 +sve-b16b16`. Verified IR calls are `llvm.aarch64.sve.fminnm.{single.}x2/x4.*` for `bf16`, `f16`, `f32`, and `f64`.

Dependencies/integration role: Complements `maxnm.c` in the same test suite, covering the FP NaN-sensitive min family and ensuring overloaded/non-overloaded spellings produce the same IR.

Risks: No explicit boundary cases for NaN propagation or diagnostics around unsupported types; this file only proves that accepted source forms resolve to the expected intrinsic symbols.

Study notes: The layout is a direct analog of `maxnm.c`. Useful reading pattern: compare function names, tuple types, and the expected intrinsic name; each wrapper is intentionally one-to-one.
