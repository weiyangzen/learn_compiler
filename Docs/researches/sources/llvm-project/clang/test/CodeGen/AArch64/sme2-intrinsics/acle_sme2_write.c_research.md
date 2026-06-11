# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_write.c

Source group: `group-005120-0f651f0c2ccc`
Grouped report: `Docs/researches/groups/group-005120-0f651f0c2ccc_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_write.c`
Purpose: Large CodeGen matrix for SME2 ZA write intrinsics, covering horizontal/vertical writes and generic `svwrite_za*` forms across element widths, vector-group sizes, and tuple arities.

Important symbols/configuration: `<arm_sme.h>` plus a four-token `SVE_ACLE_FUNC` macro that concatenates operation, element suffix, and group suffix; functions use `__arm_streaming` with `__arm_inout("za")`, so ZA state is part of the ABI contract. Checks target intrinsics such as `llvm.aarch64.sme.write.hor.vg2.*`, `.ver.vg4.*`, and generic `write.vg1x2` / `write.vg1x4`.

Dependencies/integration: This file sits at the ACLE-to-LLVM boundary for ZA tile writes. It depends on Clang recognizing ZA state attributes and emitting the correct intrinsic variant, element type, slice selector, and tuple-lane operand list.

Risks: The immediate first argument varies by ZA element size (`0` for ZA8, `1` for ZA16, `3` for ZA32, `7` for ZA64); since these constants are magic in the source, maintenance requires knowing they are part of the encoded tile-slice addressing contract. The file is very repetitive, so silent copy/paste drift is a realistic risk, especially around hor/ver and vg2/vg4 distinctions.

Study notes: This is the strongest ABI-oriented file in the set. It shows how tuple types are lowered into multiple scalable-vector operands and how ZA/streaming attributes annotate side-effecting tile operations without ordinary memory stores.
