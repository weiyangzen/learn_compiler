# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgm107.c

## Purpose
`ctxgm107.c` defines the Maxwell GM107 PGRAPH context register tables and generation helpers. It is the base Maxwell context implementation reused by later GM/GP files for bundle, pagepool, attribute-buffer, attribute layout, and SM-ID programming.

## Important APIs/Data Structures
- Table sections include `gm107_grctx_init_icmd_0`, `gm107_grctx_init_b097_0`, hub tables, GPC tables, TPC tables, and PPC tables.
- Pack arrays include `gm107_grctx_pack_icmd`, `gm107_grctx_pack_mthd`, `gm107_grctx_pack_hub`, `gm107_grctx_pack_gpc_0`, `gm107_grctx_pack_gpc_1`, `gm107_grctx_pack_tpc`, and `gm107_grctx_pack_ppc`.
- `gm107_grctx_generate_bundle()` patches bundle buffer addresses and the `0x4064c8` state/token limits.
- `gm107_grctx_generate_pagepool()` extends GK104 pagepool generation by setting `0x418e30`.
- `gm107_grctx_generate_attrib()` lays out per-PPC attribute and alpha regions in the context buffer.
- `gm107_grctx_generate_attrib_cb()` extends GF100 attribute CB setup by programming `0x419c2c`.
- `gm107_grctx_generate_sm_id()` writes SM IDs to TPC and GPC register views.
- `gm107_grctx` is the exported base Maxwell `gf100_grctx_func`.

## Control Flow
The common `gf100_grctx_generate_main` consumes the GM107 pack tables and callbacks. During generation, the shared flow applies MMIO/table packs, calls the Maxwell bundle/pagepool/attribute helpers, computes per-GPC/PPC offsets from `gr->ppc_tpc_nr`, writes SM-ID mappings, and applies special register hooks such as `.r406500`, `.r419e00`, and `.r419f78`.

## Dependencies
- Includes `ctxgf100.h`, `<subdev/fb.h>`, and `<subdev/mc.h>`.
- Reuses GF100, GF117, GK104, and GK110 helper callbacks.
- Relies on macros such as `PPC_UNIT`, `TPC_UNIT`, and `GPC_UNIT` from the included context infrastructure.
- Uses `nvkm_mask()` and `nvkm_wr32()` for direct device writes.

## Integration Points
- Later Maxwell/Pascal files reference the exported helper functions from this file.
- `gm107_grctx` integrates table packs with common context generation and establishes Maxwell buffer sizing conventions.
- Attribute callback sizing remains `gf100_grctx_generate_attrib_cb_size`, while layout and CB programming are Maxwell-specific.

## Risks
- Attribute and alpha offsets are manually calculated across GPC/PPC topology; mistakes can overlap context regions.
- `gm107_grctx_generate_bundle()` derives `state_limit` from both hardware depth and buffer size, so incorrect size constants can underprogram or overprogram state.
- The table-heavy method and register initialization is difficult to audit semantically and is sensitive to chip stepping differences.

## Test/Build Signals
- Build coverage should catch missing shared symbols and exported helper declarations.
- Runtime validation should exercise channel creation, context switching, graphics methods, bundle/pagepool allocation, and per-SM scheduling on GM107.
- Failures may show as MMIO context patch errors, SM-ID/topology mismatches, or hangs after `.r419e00`/`.r419f78` register programming.
