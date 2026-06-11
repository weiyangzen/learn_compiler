# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mlal.c

Source group: `group-005117-1711a3523ccd`
Grouped report: `Docs/researches/groups/group-005117-1711a3523ccd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mlal.c`
Purpose: CodeGen test for widening/long multiply-accumulate SME2 operations into ZA, covering FP16/BF16 and signed/unsigned 16-bit integer sources across multi, single, and indexed-lane forms.

Important symbols/configuration: Same `arm_sme.h` and 5-part `SVE_ACLE_FUNC` macro shape as `mla.c`. Functions are `__arm_streaming __arm_inout("za")`; RUN lines need `+sme +sme2`. Checked IR intrinsics are widening families: `llvm.aarch64.sme.fmlal.*` for `f16`/`bf16`, `umlal.*` for `u16`, and `smlal.*` for `s16`, with `vg2x1/vg2x2/vg2x4`, `single`, and `lane` variants.

Dependencies/integration role: Verifies that Clang selects the correct widening accumulate intrinsic family and vector grouping for ZA32 accumulation from 16-bit source elements, including tuple coercions and scalar/lane forms.

Risks: This is broad naming/signature coverage but still no semantic testing of widening behavior or saturation/rounding concerns. Lane coverage uses only the literal index `7`, so boundary diagnostics are not exercised here.

Study notes: `za32` is consistent across all visible forms because these are widening-from-16-bit accumulates into 32-bit ZA slices. The IR stem cleanly encodes source domain: `fmlal` for floating/bfloat, `smlal`/`umlal` for signed/unsigned integer.
