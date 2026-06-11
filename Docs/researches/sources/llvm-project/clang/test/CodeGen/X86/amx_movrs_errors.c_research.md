# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_movrs_errors.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_movrs_errors.c`
- Purpose/config: Diagnostic test for MOVRS macros under `+amx-movrs`, checking immediate tile-index range enforcement on `_tile_loaddrs` and `_tile_stream_loaddrs`.
- Integration/risks/study notes: The negative `-1` case surfaces as `255`, showing unsigned-immediate normalization before range checking. Coverage is limited to frontend constant validation.
