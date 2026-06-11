# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_fp8.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_fp8.c`
- Purpose/config: Smoke test for AMX FP8 builtins under `+amx-fp8`, checking direct lowering of `_tile_dpbf8ps`, `_tile_dpbhf8ps`, `_tile_dphbf8ps`, and `_tile_dphf8ps`.
- Integration/risks/study notes: Useful as the low-level builtin counterpart to the typed FP8 API file. Coverage is intentionally narrow: it proves the four instruction names map to the expected LLVM intrinsics.
