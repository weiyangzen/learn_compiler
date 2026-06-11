# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_st1h.c

Source group: `group-005141-da53a4311948`
Grouped report: `Docs/researches/groups/group-005141-da53a4311948_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_st1h.c`
- Purpose: validates narrowing halfword stores from 32-bit and 64-bit source lanes into 16-bit memory elements.
- Important symbols/configuration: same `MODE_ATTR`/`SVE_ACLE_FUNC` structure; both direct stores and many scatter forms are covered, with scatter excluded under SME.
- Codegen pattern under test: source vectors are `trunc`ated to `i16`; plain stores use `llvm.masked.store.nxv*i16`; scatter variants use the `nxv*i16` store intrinsics with signed/unsigned offset and index addressing; scalar base plus scalar index multiplies by 2 via `shl i64 ..., 1`.
- Dependencies/integration: another slice of the ACLE narrowing-store matrix, complementing `st1b` and `st1w`.
- Risks/study notes: the tests verify that scaling follows 16-bit destination element size and that signed-vs-unsigned offset forms pick the correct `sxtw`/`uxtw` intrinsics.
