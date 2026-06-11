# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_tf32_api.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_tf32_api.c`
- Purpose/config: Typed API test for `__tile_mmultf32ps` under `+amx-tf32 +amx-bf16 +avx512f`. It checks the standard cast-to-tile, call `llvm.x86.tmmultf32ps.internal`, cast-back pattern.
- Integration/risks/study notes: Mirrors the AMX API design used elsewhere, so it is a good comparison point for how newer instruction families plug into the same tile representation. Coverage is emission-only.
