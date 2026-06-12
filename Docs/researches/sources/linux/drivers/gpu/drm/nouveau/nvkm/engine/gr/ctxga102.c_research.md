# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxga102.c

## Purpose
Defines the GA102 graphics context-generation function table and small GA102-specific register programming helpers. It adapts the GV100/TU102/GM/GP context-generation machinery for Ampere GA102.

## Important APIs/Data Structures
Exports `ga102_grctx`, a `struct gf100_grctx_func`. Local helpers are `ga102_grctx_generate_sm_id()`, `ga102_grctx_generate_unkn()`, and `ga102_grctx_generate_r419ea8()`. The function table selects inherited generators for main context generation, bundle, pagepool, attribute buffer, attributes, unknown buffer, ROP mapping, and several register patches, while setting GA102 buffer sizes and attribute counts.

## Control Flow
During context generation, shared `gf100_grctx_generate_main()` calls callbacks from `ga102_grctx`. GA102 SM ID programming first maps TPC IDs through `gv100_gr_nonpes_aware_tpc()` and writes the SM ID to a TPC unit register. The unknown callback sets specific bits in `0x41980c` and `0x41be08`. The `r419ea8` callback mirrors `0x504728` with bit `0x08000000` set into `0x419ea8`.

## Dependencies
Depends on `ctxgf100.h` for the context function interface and declarations of inherited generators. It calls GA/VG/TU/GP-era helpers such as `gv100_gr_nonpes_aware_tpc()`, `gm107_grctx_generate_bundle()`, `gp100_grctx_generate_pagepool()`, `gp102_grctx_generate_attrib_cb_size()`, `gv100_grctx_generate_attrib_cb()`, `tu102_grctx_generate_unknown()`, and `gm200_grctx_generate_r406500()`.

## Integration Points
The `ga102_grctx` symbol is referenced by the GA102 GR engine implementation to generate golden graphics contexts. It plugs into the GF100 context generator pipeline through the shared function table in `ctxgf100.h`.

## Risks
Most behavior is inherited from earlier generations; incompatibility in one reused callback can misconfigure GA102 contexts. Buffer sizes and counts (`bundle_size`, `pagepool_size`, `unknown_size`, `attrib_nr`, `gfxp_nr`) are hardware constants and must match firmware/hardware expectations. SM ID mapping relies on non-PES-aware translation.

## Test/Build Signals
Build requires all inherited context helper symbols to be linked through Kbuild. Runtime signals include successful GA102 GR context generation, valid SM ID programming, no FECS/context-switch failures, and graphics workloads running without context corruption.
