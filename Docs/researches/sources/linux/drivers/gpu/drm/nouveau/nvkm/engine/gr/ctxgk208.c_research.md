# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk208.c

## Purpose
`ctxgk208.c` provides the GK208 PGRAPH context register packs and function table. It adapts the GK110/GK104/GF117 context-generation framework for GK208 by supplying chip-specific ICMD, hub, GPC, TPC, and PPC register defaults.

## Important APIs/Data Structures
- `gk208_grctx_init_icmd_0[]` defines a large method/init-command register program.
- Hub-related arrays include `gk208_grctx_init_fe_0`, `gk208_grctx_init_ds_0`, `gk208_grctx_init_pd_0`, `gk208_grctx_init_rstr2d_0`, and `gk208_grctx_init_be_0`.
- GPC arrays include `gk208_grctx_init_prop_0`, `gk208_grctx_init_gpc_unk_1`, `gk208_grctx_init_setup_0`, `gk208_grctx_init_crstr_0`, and `gk208_grctx_init_gpm_0`.
- TPC/PPC arrays include `gk208_grctx_init_tex_0`, `gk208_grctx_init_sm_0`, and `gk208_grctx_init_cbm_0`.
- Pack arrays group the init tables into `.hub`, `.gpc_0`, `.gpc_1`, `.tpc`, `.ppc`, and `.icmd` domains.
- `gk208_grctx` is the exported `gf100_grctx_func`.

## Control Flow
Runtime control is table-driven. The GR context code selects `gk208_grctx`, calls `gf100_grctx_generate_main`, then shared code walks the GK208 pack arrays. Shared functions still provide bundle, pagepool, attribute, ROP mapping, alpha/beta, distribution, GPC/TPC count, and special register behavior.

## Dependencies
- Includes `ctxgf100.h`.
- Reuses common GF100, GF117, GK104, and GK110 init arrays and callbacks.
- Depends on `gk110_grctx_generate_r419f78()` for the `.r419f78` callback.

## Integration Points
- `gk208_grctx` is the chip contract consumed by the GK208 GR implementation.
- Non-static init arrays such as `gk208_grctx_init_rstr2d_0`, `gk208_grctx_init_prop_0`, and `gk208_grctx_init_crstr_0` can be referenced by related chips.
- Context sizes are provided by the function table: bundle size `0x3000`, pagepool size `0x8000`, attribute counts, alpha counts, and token depth `0x200`.

## Risks
- The file mixes local tables with inherited GK110/GK104/GF117 blocks; a value that is correct for GK208 may not be safe if promoted into a shared table.
- Address/value tables are opaque and hardware-sensitive.
- The smaller bundle token and GPM FIFO depth compared with larger Kepler chips can expose allocation or scheduling assumptions.

## Test/Build Signals
- Build should verify all referenced shared tables and callbacks resolve.
- Runtime tests should exercise channel creation, context switches, 3D methods, texture/SM work, and ROP paths on GK208.
- Watch for failures around bundle initialization, ICMD application, and register restore mismatches in PGRAPH logs.
