# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bext.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bext.c`
- Purpose: Companion test for bit extract intrinsics `svbext*`, again with streaming-mode feature gating and scalar `_n_` coverage.
- Important symbols/config: Same run structure and `STREAMING` macro as `bdep`; checks `llvm.aarch64.sve.bext.x.*` for `u8/u16/u32/u64`.
- Dependencies/integration/risks/study notes: Integration role mirrors `bdep`: correct intrinsic selection plus compile-time acceptance/rejection under SME feature combinations. Study `bdep` and `bext` together as the bit-permute pair.
