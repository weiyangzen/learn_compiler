# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_ldnt1uw.c

Source group: `group-005149-86bfb01b6662`
Grouped report: `Docs/researches/groups/group-005149-86bfb01b6662_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_ldnt1uw.c`
- Purpose: unsigned word non-temporal gather tests for `svldnt1uw_*`.
- Important symbols/config: same macro/test harness pattern, but only 64-bit result forms are visible.
- Dependencies and lowering: uses `llvm.aarch64.sve.ldnt1.gather.scalar.offset.nxv2i32.nxv2i64`, `...gather.nxv2i32.p0`, and `...gather.index.nxv2i32.p0`; scalar-base index paths explicitly `shl` by 2.
- Integration role: validates zero-extending 32-bit gathers into 64-bit SVE vectors, matching the signed-word file except for extension semantics.
- Risks/study notes: strongest comparison point is `ldnt1sw`: same address lowering, different widening (`zext` instead of `sext`).
