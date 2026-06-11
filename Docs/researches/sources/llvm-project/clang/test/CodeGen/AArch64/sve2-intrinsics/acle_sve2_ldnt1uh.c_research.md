# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_ldnt1uh.c

Source group: `group-005149-86bfb01b6662`
Grouped report: `Docs/researches/groups/group-005149-86bfb01b6662_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_ldnt1uh.c`
- Purpose: unsigned halfword gather-load coverage for `svldnt1uh_*`, including offset and index forms.
- Important symbols/config: same test harness pattern; visible functions span vector-base, pointer-base+offset/index, and vector-base+scalar offset/index.
- Dependencies and lowering: uses `llvm.aarch64.sve.ldnt1.gather.scalar.offset.*`, `...gather.nxv*i16.p0`, `...gather.uxtw.nxv4i16.p0`, and `...gather.index.nxv2i16.p0`; scalar-base index lowers to `shl ... , 1`.
- Integration role: verifies unsigned halfword widening and correct address-mode lowering for both 32-bit and 64-bit destinations.
- Risks/study notes: this is the unsigned mirror of `ldnt1sh`; the key study point is that index scaling remains element-size-based while widening switches to `zext`.
