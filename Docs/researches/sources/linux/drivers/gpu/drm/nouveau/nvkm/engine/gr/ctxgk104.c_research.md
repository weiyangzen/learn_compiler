# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk104.c

## Purpose
Defines GK104/Kepler graphics context generation. It supplies Kepler-specific ICMD/MTHD/hub/GPC/TPC/PPC tables, bundle/pagepool/LTC patching, PPC-aware alpha/beta table generation, and several Kepler register tweaks.

## Important APIs/Data Structures
Exports `gk104_grctx`, `gk104_grctx_pack_icmd`, `gk104_grctx_init_a097_0`, `gk104_grctx_init_memfmt_0`, `gk104_grctx_init_ds_0`, `gk104_grctx_init_scc_0`, `gk104_grctx_init_gpm_0`, `gk104_grctx_init_pes_0`, `gk104_grctx_pack_hub`, `gk104_grctx_pack_tpc`, `gk104_grctx_pack_ppc`, and helper callbacks for pagepool, bundle, LTC patching, unknown register masks, GPC/TPC count, alpha/beta tables, `r419f78`, and `r418800`.

## Control Flow
The shared GF100 generator applies GK104 packs and callbacks. Bundle generation first calls the GF100 bundle setup, then patches state/token limits at `0x4064c8`. Pagepool generation extends GF100 setup by enabling `0x4064cc`. LTC patching snapshots two LTC registers and writes them into the context patch stream. Alpha/beta generation iterates GPC/PPC topology and alternates alpha/beta assignment across PPC TPC masks, writing masks to `0x406800` and `0x406c00`. Other callbacks set Kepler-specific enable bits and counts.

## Dependencies
Depends on `ctxgf100.h`, framebuffer, and MC headers. It reuses GF100 base generation, GF117 attribute/ROP/dist-skip callbacks, and GF100 SM/TPC ID helpers.

## Integration Points
`gk104_grctx` is consumed by GK104 GR engine code and is also a template for later Kepler variants. Exported packs and helpers are declared in `ctxgf100.h` for reuse by other context files.

## Risks
Kepler adds PPC-aware topology handling and bundle token limits; mistakes can cause context buffer overflow, bad scheduling, or rendering errors. LTC patching explicitly notes uncertainty about correct modification. Some register tweak code is disabled under `if (0)`, documenting unresolved chipset/VBIOS behavior.

## Test/Build Signals
Build requires GF100/GF117 helper symbols and exports GK104 symbols for later variants. Runtime signals include successful GK104 context generation, correct PPC/TPC topology programming, no bundle/pagepool errors, and stable graphics workloads across context switches.
