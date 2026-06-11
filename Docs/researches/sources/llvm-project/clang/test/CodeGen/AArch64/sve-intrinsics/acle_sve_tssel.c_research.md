# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_tssel.c

Source group: `group-005143-727bbe61babf`
Grouped report: `Docs/researches/groups/group-005143-727bbe61babf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_tssel.c`
- Purpose: analogous to `tsmul.c`, but for `svtssel` floating-point selection/transformation intrinsics.
- Important symbols/config: same lightweight macro setup, same per-width trio of tests, same absence of SME handling.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.ftssel.x.*`.
- Integration role: validates front-end binding from `svtssel_*` ACLE names to the corresponding typed LLVM intrinsics with integer-vector secondary operands.
- Risks: coverage is again thin and purely structural; only direct lowering is checked. Any future API expansion or predicate forms would need separate tests.
- Study notes: this file pairs naturally with `tsmul.c`; together they show a small family of unpredicated FP-vector intrinsics that differ mainly by intrinsic stem (`ftssel` vs `ftsmul`).
