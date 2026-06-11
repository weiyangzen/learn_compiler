# Research: sources/llvm-project/clang/lib/Headers/amxmovrsintrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/amxmovrsintrin.h`
- Purpose: AMX MOVRS extension header for loading tile rows with `tileloaddrs`/`tileloaddrst1`.
- Symbols/configuration: enabled through `<immintrin.h>` on `__x86_64__`; `__DEFAULT_FN_ATTRS_MOVRS` targets `"amx-movrs"`; provides macro and typed forms for regular and streaming row loads.
- Dependencies/integration: depends on `__tile1024i` and the AMX base model from `amxintrin.h`; wrappers parallel the base `_tile_loadd`/`__tile_loadd` API but bind to MOVRS-specific builtins.
- Risks/study notes: there is no store or compute logic here, only alternative load instructions; study it as a small extension layer on top of the common AMX tile-shape contract.
