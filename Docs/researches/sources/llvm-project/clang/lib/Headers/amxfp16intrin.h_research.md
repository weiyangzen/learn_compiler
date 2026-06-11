# Research: sources/llvm-project/clang/lib/Headers/amxfp16intrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/amxfp16intrin.h`
- Purpose: AMX FP16 dot-product API accumulating into FP32 tile results.
- Symbols/configuration: gated by `<immintrin.h>` and `__x86_64__`; `__DEFAULT_FN_ATTRS` targets `"amx-fp16"`; exposes both macro `_tile_dpfp16ps` and typed `__tile_dpfp16ps`.
- Dependencies/integration: implemented as a direct builtin wrapper plus an internal helper that takes explicit tile dimensions; relies on `__tile1024i` from the base AMX header.
- Risks/study notes: the header itself does no tile-shape validation; study the `(row,col)` propagation pattern because the typed API is just a thin compiler-facing shape carrier.
