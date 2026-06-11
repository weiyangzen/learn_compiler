# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_adclb.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_adclb.c`
- Purpose: Verifies unsigned add-with-carry long bottom-half intrinsic `svadclb*`.
- Important symbols/config: Only `u32` and `u64` forms exist here; `_n_` variants splat the third operand and check `llvm.aarch64.sve.adclb.*`.
- Dependencies/integration/risks/study notes: Integration role is narrow but ABI-relevant: correct scalar/vector overload dispatch and intrinsic naming for carry-propagating arithmetic. No predicate forms are covered.
