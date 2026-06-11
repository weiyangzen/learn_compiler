# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mop4_1x2.c

Source group: `group-005118-f8a01338b748`
Grouped report: `Docs/researches/groups/group-005118-f8a01338b748_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mop4_1x2.c`
- Purpose: same MOP4 coverage as `1x1`, but with a `1x2` operand shape where `zm` is an `x2` aggregate.
- Important symbols/config: `SME_ACLE_FUNC` plus `SME_OVERLOADED_FORMS`; same feature mix as sibling MOP4 files. CHECK lines verify coercion of `sv*x2_t` aggregates into two vector IR arguments.
- Dependencies: `<arm_sme.h>` and `.1x2` LLVM intrinsics for signed, unsigned, mixed-sign, half/bfloat, and scalar float element families.
- Integration role: validates frontend ABI lowering for “single lhs, two-register rhs” ACLE signatures, including C++ mangling coverage.
- Risks: most failure modes here are aggregate coercion mismatches or intrinsic suffix mismatches; because operand types are asymmetric, accidental `1x1`/`2x1` swaps are easy during maintenance.
- Study notes: this file is primarily about call-shape ABI: `zn` stays scalar-vector, `zm` expands into `ZM_COERCE0/1` in IR.
