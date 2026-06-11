# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sbclt.c

Source group: `group-005154-4c4d98dffb90`
Grouped report: `Docs/researches/groups/group-005154-4c4d98dffb90_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sbclt.c`
- Purpose: Mirrors `sbclb` coverage for the top-half subtract-with-carry long intrinsic `svsbclt`.
- Important symbols/config: same overload macro, same AArch64/SVE2 codegen harness, same unsigned-only visible API surface for 32-bit and 64-bit element widths.
- Lowering details: checks `llvm.aarch64.sve.sbclt.nxv4i32` and `.nxv2i64`; scalar helpers again splat the third operand before calling the intrinsic.
- Dependencies/integration role: validates that Clang distinguishes `sbclt` from `sbclb` and preserves operand ordering for the top-half carry-chain variant.
- Risks/study notes: as with `sbclb`, this is a structural IR test only; if studying these intrinsics, compare operand shapes and intrinsic names first, because that is the only visible distinction enforced here.
