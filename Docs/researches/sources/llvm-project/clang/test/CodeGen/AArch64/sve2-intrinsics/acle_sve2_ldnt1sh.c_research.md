# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_ldnt1sh.c

Source group: `group-005149-86bfb01b6662`
Grouped report: `Docs/researches/groups/group-005149-86bfb01b6662_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_ldnt1sh.c`
- Purpose: same test structure for `svldnt1sh_*`, i.e. signed halfword non-temporal gathers.
- Important symbols/config: same macro and `RUN` matrix as other ACLE tests; this file adds both offset and index addressing variants.
- Dependencies and lowering: checks `llvm.aarch64.sve.ldnt1.gather.scalar.offset.*`, `...gather.nxv*i16.p0`, `...gather.uxtw.nxv4i16.p0`, and `...gather.index.nxv2i16.p0`; scalar-base index forms explicitly lower `index` via `shl i64 ..., 1`.
- Integration role: verifies that Clang maps ACLE halfword gather APIs to the right signed-extending IR across `s32/s64/u32/u64` destination types and across address forms.
- Risks/study notes: `index_*` and `offset_*` are intentionally distinct in IR; signed-load behavior is still `sext` even for unsigned result typedefs, and index scaling by element width is a key detail here.
