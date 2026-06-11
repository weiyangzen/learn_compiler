# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mla.c

Source group: `group-005117-1711a3523ccd`
Grouped report: `Docs/researches/groups/group-005117-1711a3523ccd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mla.c`
Purpose: CodeGen test for SME2 floating multiply-accumulate operations targeting ZA tiles, covering tuple/tuple, tuple/scalar, and tuple/lane forms for `f32` and `f64`.

Important symbols/configuration: `arm_sme.h`; a 5-argument `SVE_ACLE_FUNC` macro builds overloaded/non-overloaded names; functions are `__arm_streaming __arm_inout("za")`, signaling side effects on ZA state rather than returning a value. RUN lines enable `+sme +sme2 +sme-f64f64`. Checked intrinsics include `llvm.aarch64.sme.fmla.vg1x2`, `.vg1x4`, `.single.vg1x2/.vg1x4`, and `.lane.vg1x2/.vg1x4` for `nxv4f32` and `nxv2f64`.

Dependencies/integration role: Tests frontend lowering for ZA-accumulating SME intrinsics, including the ABI shape for slice index plus tuple operands and the preservation of ZA state annotations.

Risks: Lane tests use fixed immediate indices (`3` for `f32`, `1` for `f64`) but do not probe bounds or diagnostics. Because functions return `void`, the only checked behavior is side-effecting intrinsic emission, not tile contents.

Study notes: `za32` pairs with `f32`, `za64` with `f64`; `vg1x2`/`vg1x4` reflect tuple width. The distinction between plain, `single`, and `lane` forms is visible entirely in the intrinsic stem and argument list.
