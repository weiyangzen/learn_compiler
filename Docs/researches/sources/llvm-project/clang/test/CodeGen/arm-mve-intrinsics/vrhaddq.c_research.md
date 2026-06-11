# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vrhaddq.c

Source group: `group-005746-d929134fa14a`
Grouped report: `Docs/researches/groups/group-005746-d929134fa14a_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vrhaddq.c`
- Purpose: Tests rounding halving add intrinsics in MVE for selected signed/unsigned widths and masked/unmasked variants.
- Important symbols/config: `test_vrhaddq_*`, `test_vrhaddq_m_*`, `test_vrhaddq_x_*`; signedness encoded by final immediate `i32 0/1`.
- Dependencies: `<arm_mve.h>`; `llvm.arm.mve.vrhadd.*` and `llvm.arm.mve.rhadd.predicated.*`; predicate conversion via `llvm.arm.mve.pred.i2v.*`.
- Integration role: Confirms Clang lowers typed and polymorphic APIs to the same intrinsic families and preserves inactive-lane policy differences between `_m` and `_x`.
- Risks: Only a subset of widths/types is exercised. There is no scalar `_n_` coverage here, so scalar broadcast lowering for this family is not validated in this file.
- Study notes: Unmasked forms call `vrhadd`; predicated ones call `rhadd.predicated` with signedness as an explicit operand and either `inactive` or `undef` as the final vector.
