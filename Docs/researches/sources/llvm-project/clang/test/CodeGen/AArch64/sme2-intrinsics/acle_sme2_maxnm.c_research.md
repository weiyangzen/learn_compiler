# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_maxnm.c

Source group: `group-005117-1711a3523ccd`
Grouped report: `Docs/researches/groups/group-005117-1711a3523ccd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_maxnm.c`
Purpose: CodeGen test for SME2 floating-point `svmaxnm` intrinsics, ensuring Clang lowers “maximum number” operations to `fmaxnm` LLVM intrinsics for tuple and single/multi forms.

Important symbols/configuration: Same `arm_sme.h` include and `SVE_ACLE_FUNC` overload shim as adjacent tests. RUN lines enable `+sme +sme2 +sve-b16b16`; functions are `__arm_streaming`. Checked intrinsics are `llvm.aarch64.sve.fmaxnm.{single.}x2/x4.*` for `bf16`, `f16`, `f32`, and `f64`.

Dependencies/integration role: Exercises the frontend mapping from ACLE `svmaxnm` names to backend IR entrypoints, including C++ overload/mangling behavior. Unlike `max.c`, this file is FP-only, matching the visible API surface.

Risks: No negative/NaN semantic validation beyond intrinsic selection, despite `maxnm` being specifically about NaN-handling behavior. No integer coverage here, so any accidental exposure of integer overloads would be caught elsewhere, not here.

Study notes: The naming pattern is identical to `max.c` except `fmax` becomes `fmaxnm`; “single” means tuple-plus-scalar source, “multi” means tuple-plus-tuple source.
