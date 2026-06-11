# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_st1w.c

Source group: `group-005141-da53a4311948`
Grouped report: `Docs/researches/groups/group-005141-da53a4311948_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_st1w.c`
- Purpose: validates narrowing word stores from 64-bit source lanes into 32-bit memory elements.
- Important symbols/configuration: same macro conventions; only 64-bit source forms exist here, so the matrix is smaller than `st1b`/`st1h`; scatter is excluded under SME.
- Codegen pattern under test: source vectors are `trunc`ated from `i64` to `i32`; plain stores use masked `nxv2i32` stores; `vnum` computes vector-sized byte strides with `vscale << 3`; scatter and base+offset/index forms use the 64-bit-address variants of the scatter intrinsics, with scalar index multiplied by 4 via `shl i64 ..., 2`.
- Dependencies/integration: closes the family of narrowing store tests by checking 64-to-32-bit lowering behavior.
- Risks/study notes: despite fewer variants, this file still guards two critical semantics: truncation before store and 4-byte scaling for scalar index/offset-based addressing.
