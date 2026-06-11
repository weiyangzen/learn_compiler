# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_movrs_api.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_movrs_api.c`
- Purpose/config: Public AMX MOVRS API test under `+amx-movrs`, covering typed wrappers `__tile_loaddrs`, `__tile_stream_loaddrs`, and macro forms `_tile_loaddrs`, `_tile_stream_loaddrs`.
- Integration/risks/study notes: Verifies both typed APIs lowering to `*.internal` intrinsics and macro forms lowering straight to `llvm.x86.tileloaddrs64`/`tileloaddrst164` with immediate tile IDs. This file is useful for understanding the split between descriptor-based and immediate-index entry points.
