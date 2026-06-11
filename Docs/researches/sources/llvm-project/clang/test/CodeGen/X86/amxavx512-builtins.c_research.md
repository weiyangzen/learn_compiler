# Research: sources/llvm-project/clang/test/CodeGen/X86/amxavx512-builtins.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amxavx512-builtins.c`
- Purpose/config: Low-level builtin test for AMX-AVX512 row conversion/move builtins under `+amx-tile +amx-avx512 +avx10.2`. It covers both variable-index and immediate-index forms returning AVX512 vectors.
- Integration/risks/study notes: Important symbols are `_tile_cvtrowd2ps`, `_tile_cvtrowps2bf16{h,l}`, `_tile_cvtrowps2ph{h,l}`, `_tile_movrow`, and their immediate-suffixed forms. This file complements the typed API variant by testing immediate builtin surfaces directly.
