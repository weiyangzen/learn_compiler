# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_movrs.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_movrs.c`
- Purpose/config: Tests the low-level AMX MOVRS internal loaders under `+amx-movrs +avx512f`: `_tile_loaddrs_internal` and `_tile_loaddrst1_internal`. Checks expect `llvm.x86.tileloaddrs64.internal` and `llvm.x86.tileloaddrst164.internal`.
- Integration/risks/study notes: Important symbols are `STRIDE`, `buf`, and the explicit `row`/`col` parameters; unlike typed APIs, these helpers expose tile shape directly. Good study note for the distinction between raw internal entry points and the public typed/macro wrappers in the sibling file.
