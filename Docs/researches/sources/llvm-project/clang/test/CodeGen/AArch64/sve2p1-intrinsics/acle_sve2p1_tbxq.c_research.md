# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_tbxq.c

Source group: `group-005160-6488cb70d57b`
Grouped report: `Docs/researches/groups/group-005160-6488cb70d57b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_tbxq.c`
- Purpose: verifies `svtbxq` q-form table extension intrinsics, including passthrough behavior, lower to `llvm.aarch64.sve.tbxq.*`.
- Important symbols/configuration: same `SVE_ACLE_FUNC`/`ATTR` pattern as `tblq`; `RUN` lines again span SVE2.1, SME2.1, mixed modes, C/C++, and overloaded spellings.
- Dependencies: `<arm_sve.h>`, LLVM `tbxq` intrinsics for integer, FP, `bf16`, and `mf8` element widths, `FileCheck`, and `opt`.
- Integration role: confirms the three-operand ACLE signature is preserved in IR order as `passthru`, `zn`, `zm`, and that signed/FP forms still use unsigned index vectors of the matching width.
- Risks and study notes: mostly checks signature stability, so backend semantic bugs could still pass if the intrinsic name/types are right. This file is the companion to `tblq`: same type matrix, but with explicit passthrough vector carried into the intrinsic call.
