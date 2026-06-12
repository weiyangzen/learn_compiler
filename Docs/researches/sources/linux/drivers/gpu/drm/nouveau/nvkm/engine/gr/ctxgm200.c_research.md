# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgm200.c

## Purpose
`ctxgm200.c` defines the GM200 high-end Maxwell context function table and several topology/register helper callbacks. It builds on GM107 buffer generation but changes pagepool size, attribute limits, distribution skip handling, TPC masks, SMID configuration, and a few special register writes.

## Important APIs/Data Structures
- `gm200_grctx_generate_r419a3c()` clears selected bits in `0x419a3c`.
- `gm200_grctx_generate_r418e94()` programs `0x418e94` and `0x418e4c`.
- `gm200_grctx_generate_smid_config()` builds distribution and per-GPC SMID packing arrays from `gr->sm[]`.
- `gm200_grctx_generate_tpc_mask()` writes a packed per-GPC TPC mask to `0x4041c4`.
- `gm200_grctx_generate_r406500()` clears `0x406500`.
- `gm200_grctx_generate_dist_skip_table()` computes PPC skip masks from `ppc_tpc_nr`, `ppc_tpc_mask`, and `ppc_tpc_min`.
- `gm200_grctx` is the exported `gf100_grctx_func`.

## Control Flow
The shared main generator runs with GM107 bundle/pagepool/attribute helpers and invokes GM200-specific callbacks where present. The helper callbacks are mostly direct topology-to-register transformations: they walk SM, GPC, PPC, and TPC arrays from `struct gf100_gr`, pack byte fields into temporary arrays, and emit them with `nvkm_wr32()`.

## Dependencies
- Includes `ctxgf100.h`.
- Reuses GM107 bundle/pagepool/attribute/SM-ID callbacks and GF117/GK104 helpers.
- Uses topology constants `TPC_MAX` and `GPC_MAX`, `DIV_ROUND_UP`, `ARRAY_SIZE`, and MMIO helpers.

## Integration Points
- `gm200_grctx_generate_smid_config`, `gm200_grctx_generate_tpc_mask`, `gm200_grctx_generate_dist_skip_table`, `gm200_grctx_generate_r406500`, and `gm200_grctx_generate_r419a3c` are reused by Pascal files.
- `gm200_grctx` sets larger `.pagepool_size` and `.alpha_nr_max`/`.alpha_nr` values than GM107.
- The `.dist_skip_table`, `.tpc_mask`, and `.smid_config` callbacks tie context generation to discovered hardware topology.

## Risks
- Packed topology arrays depend on bounds implied by `TPC_MAX`, `GPC_MAX`, and `gr->func` limits; invalid topology can overflow semantic expectations even when arrays are fixed.
- Skip-table logic deliberately removes excess TPC bits until `ppc_tpc_min`; off-by-one changes would alter active TPC distribution.
- Register values in `r418e94` and `r419a3c` are magic constants with limited local explanation.

## Test/Build Signals
- Build should verify helper symbols are visible to Pascal files.
- Runtime tests should cover chips with multiple GPC/PPC/TPC combinations to validate masks and SMID distribution.
- Watch for rendering hangs, invalid SM scheduling, or context failures after floorsweeping changes.
