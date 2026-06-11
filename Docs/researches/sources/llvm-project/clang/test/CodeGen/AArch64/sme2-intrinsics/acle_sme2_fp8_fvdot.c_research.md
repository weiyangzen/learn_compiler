# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_fp8_fvdot.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_fp8_fvdot.c`
Purpose: narrow targeted test for FP8 vector dot variants `svvdot`, `svvdotb`, and `svvdott`, again proving that Clang emits `set.fpmr` followed by the correct SME FP8 intrinsic. Dependencies/configuration mirror the prior FP8 file (`+sme-f8f16 +sme-f8f32`, `<arm_sme.h>`, overloaded-form macro), and the main risk/study note is that only a few signatures are sampled, so this is more of a spot-check for naming and FPMR plumbing than exhaustive coverage.
