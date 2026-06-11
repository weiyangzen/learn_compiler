# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_amx512_errors.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_amx512_errors.c`
- Purpose/config: Diagnostic test for AMX-AVX512 row-conversion builtins under `+amx-avx512 +avx10.2`. It verifies range checking on `_tile_cvtrowd2psi`.
- Integration/risks/study notes: The important behavior is immediate-argument validation (`tile index` in `[0,7]`, row selector in `[0,255]`). This complements API/builtin lowering tests by asserting frontend constant-range enforcement.
