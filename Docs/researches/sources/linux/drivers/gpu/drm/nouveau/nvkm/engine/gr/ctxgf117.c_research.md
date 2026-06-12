# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf117.c

## Purpose
Defines GF117 graphics context generation, including hub/GPC/TPC/PPC table overrides, PPC-based attribute allocation, GF117 ROP mapping, and distribution skip-table handling.

## Important APIs/Data Structures
Exports `gf117_grctx`, `gf117_grctx_generate_attrib()`, `gf117_grctx_generate_rop_mapping()`, `gf117_grctx_generate_dist_skip_table()`, `gf117_grctx_init_pe_0`, `gf117_grctx_init_wwdx_0`, and `gf117_grctx_pack_gpc_1`. The function table uses GF119/GF108/GF100 tables in combination with GF117-specific hub, GPC, TPC, and PPC packs.

## Control Flow
The shared generator applies GF117 packs and invokes `gk104_grctx_generate_unkn()` as the unknown callback. Attribute generation programs global alpha/beta controls, then iterates GPC/PPC topology, skipping disabled PPCs and assigning beta/alpha buffer offsets per PPC. ROP mapping packs tile maps into broadcast registers at GF117-specific TP broadcast addresses. The dist skip-table callback clears eight registers in the PD range.

## Dependencies
Depends on `ctxgf100.h`, framebuffer, and MC headers. It reuses GF119, GF108, GF104, GF100, and GK104 helpers and init arrays declared through the shared header.

## Integration Points
`gf117_grctx` is consumed by GF117 GR code and contributes exported packs for later GF119/GK104-style reuse. It demonstrates the transition from per-TPC to PPC-aware context allocation.

## Risks
PPC topology math uses `ppc_mask`, `ppc_tpc_nr`, and `ppc_tpc_mask`; incorrect topology data can corrupt attribute offsets. ROP mapping duplicates GF100 logic but writes different registers, so wrong target addresses break tiling. Mixed reuse from several generations increases compatibility risk.

## Test/Build Signals
Build requires all referenced GF119/GF108/GK104 helper symbols. Runtime signals include GF117 context generation, correct PPC-aware attribute allocation, valid tiling/ROP behavior, and stable context switches.
