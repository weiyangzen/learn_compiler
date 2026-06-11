# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mop4_2x2.c

Source group: `group-005118-f8a01338b748`
Grouped report: `Docs/researches/groups/group-005118-f8a01338b748_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mop4_2x2.c`
- Purpose: full MOP4 coverage for the `2x2` aggregate/aggregate shape.
- Important symbols/config: same `SME_ACLE_FUNC` setup and feature requirements as other MOP4 files, with both normal and overloaded forms and C/C++ checks. All wrappers use immediate selector `1`.
- Dependencies: `<arm_sme.h>` and `.2x2` LLVM intrinsics for signed, unsigned, mixed-sign, half/bfloat, and float families.
- Integration role: checks the maximal aggregate ABI case: both operands split into `COERCE0/1` vectors before the intrinsic call. This is the most complete shape test in the MOP4 set.
- Risks: extremely repetitive structure increases maintenance risk; shape or family regressions may hide in one variant while peers remain correct. Mixed-sign cases are especially easy to miswire because only the intrinsic mnemonic changes.
- Study notes: this file is the best reference for the complete MOP4 matrix: shape, signedness, and destination ZA precision are all visible in one place.
