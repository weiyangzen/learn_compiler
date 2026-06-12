# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf110.c

## Purpose
Defines GF110-specific graphics context command/method tables and a small GPC setup override while otherwise reusing the GF100 generator.

## Important APIs/Data Structures
Exports `gf110_grctx_init_9197_0`, `gf110_grctx_init_9297_0`, and `gf110_grctx`. Local data includes `gf110_grctx_init_icmd_0`, `gf110_grctx_pack_icmd`, `gf110_grctx_pack_mthd`, `gf110_grctx_init_setup_0`, and `gf110_grctx_pack_gpc_0`.

## Control Flow
Context generation follows `gf100_grctx_generate_main()`. The `gf110_grctx` table swaps in GF110 ICMD/MTHD packs and GPC_0 pack, while leaving hub/GPC_1/ZCULL/TPC and helper callbacks inherited from GF100.

## Dependencies
Depends on `ctxgf100.h` for GF100 base packs and helper callbacks. GF119 references GF110 method init arrays, so these exports form a cross-file dependency.

## Integration Points
The GF110 GR engine uses `gf110_grctx` for context generation. GF119 context setup reuses the GF110 method class init arrays for classes `0x9197` and `0x9297`.

## Risks
GF110-specific ICMD/MTHD tables are long hardware constants; wrong entries can break class initialization or indirect command setup. The implementation inherits GF100 buffer sizes and attribute values, so it assumes GF110 remains compatible with those sizes.

## Test/Build Signals
Build requires GF100 symbols and provides GF110 arrays for later links. Runtime signals include successful GF110 context creation and method-class initialization for the GF110-specific graphics classes.
