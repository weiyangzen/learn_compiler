# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1uw.c

Source group: `group-005130-8482d5ae89a8`
Grouped report: `Docs/researches/groups/group-005130-8482d5ae89a8_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1uw.c`
- Purpose: Verifies `svld1uw*` lowering, i.e. unsigned 32-bit loads widened to 64-bit lanes, for direct, `vnum`, gather-offset, gather-index, and base-vector forms.
- Important configuration: Same Clang/FileCheck setup as the rest of the group, covering C, C++, overloaded forms, and assembly acceptance under SVE/SME.
- Important symbols: `test_svld1uw_{s64,u64}`, `*_vnum_*`, and gather helpers for `_u64base`, signed/unsigned 64-bit offsets, signed/unsigned 64-bit indices, and base-plus-scalar index/offset.
- Dependencies and lowering patterns: Direct loads use `llvm.masked.load.nxv2i32` then `zext` to `nxv2i64`. Scalar-index gather forms multiply index by 4 via `shl i64 ..., 2`, reflecting 32-bit source elements.
- Integration role: Unsigned complement to `ld1sw.c`; together they check that Clang keeps the same addressing-mode lowering while switching only the widening semantics.
- Risks: Signed destination variants still zero-extend because the load source is unsigned word. Only 64-bit lane results are covered in the visible file. SME gather paths remain untested due to the preprocessor guard.
- Study notes: This file is structurally almost a diff against `ld1sw.c`: same address calculations and intrinsic families, different final extension. It is a compact reference for how signedness affects widening without changing gather selection.
