# Research: sources/llvm-project/clang/test/CodeGen/X86/amxcomplex-builtins.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amxcomplex-builtins.c`
- Purpose/config: Low-level builtin smoke test for AMX complex instructions `_tile_cmmimfp16ps` and `_tile_cmmrlfp16ps` under `+amx-tile +amx-complex`.
- Integration/risks/study notes: Confirms direct lowering to `llvm.x86.tcmmimfp16ps` and `llvm.x86.tcmmrlfp16ps`. This is the builtin-only counterpart to the typed API and diagnostic files.
