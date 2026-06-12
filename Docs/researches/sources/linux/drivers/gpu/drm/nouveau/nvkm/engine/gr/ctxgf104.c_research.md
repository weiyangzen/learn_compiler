# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf104.c

## Purpose
Defines GF104-specific graphics context table overrides while reusing the GF100 context-generation pipeline. It mainly customizes TPC texture, L1 cache, and SM initialization values.

## Important APIs/Data Structures
Exports `gf104_grctx_init_tex_0`, `gf104_grctx_init_l1c_0`, `gf104_grctx_init_sm_0`, and `gf104_grctx`. A local `gf104_grctx_pack_tpc` combines GF100 PE/WWDX/MPC/TPCCS packs with GF104 TEX/L1C/SM packs.

## Control Flow
There is no independent algorithm beyond table selection. When the shared generator processes `gf104_grctx`, it uses GF100 hub/GPC/ZCULL/ICMD/MTHD packs and the GF104 TPC pack, then calls GF100 helper callbacks for bundle, pagepool, attributes, floorsweep, ROP mapping, alpha/beta tables, max-way eviction, and `r419cb8`.

## Dependencies
Depends on `ctxgf100.h` for GF100 packs, helper functions, and `struct gf100_grctx_func`.

## Integration Points
The GF104 GR engine references `gf104_grctx` to generate contexts. The exported GF104 init arrays are also declared in `ctxgf100.h` for reuse by later derivatives.

## Risks
GF104 differs only in a few TPC tables here, so accidental fallback to GF100 values could appear as shader/texture/cache instability. Buffer sizes and attribute counts are inherited from GF100 and must remain valid for GF104.

## Test/Build Signals
Build requires GF100 base symbols and this exported `gf104_grctx`. Runtime signals include successful GF104 context generation, shader/TEX workloads executing, and stable context switches under graphics load.
