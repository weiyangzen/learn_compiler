# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_tf32_errors.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_tf32_errors.c`
- Purpose/config: Diagnostic test for `_tile_mmultf32ps` range checking and distinct-tile constraints under `+amx-tf32`.
- Integration/risks/study notes: Documents the same frontend validation style used across AMX families: tile IDs in `[0,7]` and forbidden aliasing among operands. No IR or API-level coverage here.
