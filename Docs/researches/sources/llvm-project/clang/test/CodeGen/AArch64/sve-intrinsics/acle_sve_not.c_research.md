# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_not.c

Source group: `group-005137-68a54b961c49`
Grouped report: `Docs/researches/groups/group-005137-68a54b961c49_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_not.c`
- Purpose: Broad regression test for bitwise `svnot*` over signed, unsigned, and predicate types.
- Important symbols/config: Covers `_z/_m/_x` for `s8/s16/s32/s64` and `u8/u16/u32/u64`, plus boolean `svnot_b_z`; integer forms lower to `llvm.aarch64.sve.not.*`; boolean form lowers to `llvm.aarch64.sve.eor.z.nxv16i1` with `pg` as the inversion mask.
- Dependencies: `<arm_sve.h>`, mask conversion intrinsics for narrower lanes, and FileCheck expectations for inactive seeds.
- Integration role: Verifies Clang treats integer `not` as a predicated data op and boolean `not` as predicate XOR-with-mask, which is ABI/tooling relevant because `svbool_t` is represented differently from data vectors.
- Risks: The boolean lowering is non-obvious and could change if a dedicated predicate-not intrinsic is introduced; duplicated signed/unsigned coverage mostly checks the same IR shape and may miss type-system-only issues.
- Study notes: This file is a strong example of type-driven lowering divergence: same ACLE concept, but predicate inversion uses predicate algebra while integer inversion uses element-wise data intrinsics.
