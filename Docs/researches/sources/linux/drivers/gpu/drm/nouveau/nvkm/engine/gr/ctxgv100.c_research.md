# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgv100.c

## Purpose
`ctxgv100.c` defines the Volta GV100 GR context variant. It adds a VEID bundle initialization pack, Volta-specific attribute and attribute-CB programming, custom ROP/tile mapping, special register toggles, non-PES-aware SM-ID programming, and an unknown setup sequence.

## Important APIs/Data Structures
- `gv100_grctx_init_sw_veid_bundle_init_0[]` and `gv100_grctx_pack_sw_veid_bundle_init[]` initialize SW VEID bundle state.
- `gv100_grctx_generate_attrib()` uses the Pascal-style `gfxp_nr` layout but with GV100-specific final registers.
- `gv100_grctx_generate_attrib_cb()` extends GM107 CB setup by programming `0x419e00` and `0x419e04`.
- `gv100_grctx_generate_rop_mapping()` packs tile mappings into several register windows and writes broadcast mapping values.
- `gv100_grctx_generate_r400088()` toggles bits `0x00060000` in `0x400088`.
- `gv100_grctx_generate_sm_id()` maps TPC indices through `gv100_gr_nonpes_aware_tpc()` before programming SM IDs.
- `gv100_grctx_generate_unkn()` and `gv100_grctx_unkn88c()` program special control bits.
- `gv100_grctx` is the exported `gf100_grctx_func`.

## Control Flow
The shared main path uses the GV100 function table. It applies the optional SW VEID bundle init pack, generates bundles/pagepool through reused helpers, patches GV100 attribute and CB state, writes Volta ROP mappings from `gr->tile[]`, applies distribution/topology callbacks, and uses GV100-specific register toggles where the common generator calls them.

## Dependencies
- Includes `ctxgf100.h`.
- Reuses GM107 bundle, GP100 pagepool/SMID config, GP102 attribute-CB sizing, GM200 distribution and `r406500`, and GK104 GPC/TPC count helpers.
- Uses `gv100_gr_nonpes_aware_tpc()` and unit macros from the GR context infrastructure.
- Uses `nvkm_mask()`, `nvkm_wr32()`, and `nvkm_rd32()` for direct register access.

## Integration Points
- `gv100_grctx` is the Volta GR context contract.
- The `.sw_veid_bundle_init` function-table field is a Volta-specific integration point absent from earlier files in this group.
- ROP mapping consumes `gr->tile[]`, `gr->tpc_total`, and `gr->screen_tile_row_offset`, tying the context generator to topology discovery.

## Risks
- `gv100_grctx_generate_rop_mapping()` divides by `gr->tpc_total` through modulo operations; invalid zero topology would be fatal.
- Non-PES-aware TPC remapping means SM-ID programming cannot be copied from Pascal without preserving the mapping call.
- The unknown register toggles use read-backs after masks in `gv100_grctx_unkn88c`; removing them may alter ordering or posting behavior.

## Test/Build Signals
- Build should confirm GV100-specific helper declarations and shared helper references resolve.
- Runtime validation should cover VEID bundle init, ROP/tile mapping, context switches, and workloads spanning multiple GPC/TPC layouts.
- Suspicious failures include bad tile routing, SM-ID mismatches, and hangs around unknown register toggle points.
