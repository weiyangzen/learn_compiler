# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-fcvt-intrinsics.c

Source group: `group-005107-9f492692867f`
Grouped report: `Docs/researches/groups/group-005107-9f492692867f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-fcvt-intrinsics.c`
Purpose: broad scalar conversion test suite for AArch64 NEON ACLE conversion intrinsics, especially rounding-mode-specific float-to-int operations. Important symbols are the `vcvtx*`, `vcvta*`, `vcvtm*`, `vcvtn*`, `vcvtp*`, and saturating `vcvts`/`vcvtd` wrappers; checks distinguish dedicated AArch64 intrinsics like `llvm.aarch64.neon.fcvtas/fcvtms/fcvtns/fcvtps` from generic saturating conversions `llvm.fptosi.sat` and `llvm.fptoui.sat`. Dependencies are `arm_neon.h`, AArch64/ARM target registration, and `mem2reg`; all functions are scalar wrappers even though they live in a NEON test area. Integration role: documents the frontend contract for mapping ACLE rounding families onto precise LLVM intrinsics, which is ABI-relevant because scalar NEON intrinsics still need exact lowering. Risks/study notes: this file is dense but systematic; the main thing to learn is that different ACLE suffix families correspond to materially different IR intrinsics, not just flags on one shared conversion op.
