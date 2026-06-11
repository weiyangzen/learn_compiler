# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p2-intrinsics/acle_sve2p2_compact.c

Source group: `group-005161-a656727fd17f`
Grouped report: `Docs/researches/groups/group-005161-a656727fd17f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p2-intrinsics/acle_sve2p2_compact.c`
- Purpose: Verifies `svcompact_*` lowering for selected integer and FP element types under SVE2.2/SME2.2.
- Important symbols/config: Header inclusion switches on `__ARM_FEATURE_SME`: SME builds use `"arm_sme.h"` plus `STREAMING __arm_streaming`, otherwise `"arm_sve.h"`. `SVE_ACLE_FUNC` supports overloaded names.
- Dependencies: `clang_cc1`, `opt -passes=mem2reg,tailcallelim`, FileCheck, and feature-gated runs for SVE2.2/SME2.2. Wider-than-8-bit element types need `convert.from.svbool`.
- Integration role: Confirms direct lowering to `llvm.aarch64.sve.compact.*`, with predicate shape conversion only where the lane width requires it.
- Risks: Visible coverage is partial: the file checks `s8/s16/u8/u16/mf8/f16/bf16` only. There is no evidence here for 32/64-bit compact forms, so conclusions should stay limited to the shown matrix.
- Study notes: `mf8` shares the `nxv16i8` path with 8-bit integers; `f16` and `bf16` share the 8-lane predicate-conversion pattern.
