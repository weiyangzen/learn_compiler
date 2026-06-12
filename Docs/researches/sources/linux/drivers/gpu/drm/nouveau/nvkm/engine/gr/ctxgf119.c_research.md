# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf119.c

## Purpose
Defines GF119 graphics context initialization packs and function table. It reuses GF108 behavior for unknown register enables and attribute generation while supplying GF119-specific ICMD/MTHD, hub, GPC, and TPC tables.

## Important APIs/Data Structures
Exports `gf119_grctx`, `gf119_grctx_pack_icmd`, `gf119_grctx_pack_mthd`, `gf119_grctx_init_fe_0`, `gf119_grctx_init_be_0`, `gf119_grctx_init_prop_0`, `gf119_grctx_init_gpc_unk_1`, `gf119_grctx_init_crstr_0`, and `gf119_grctx_init_sm_0`. Local packs compose GF119 hub, GPC_0, and TPC register initialization.

## Control Flow
The shared GF100 generator drives context creation. The `gf119_grctx` table selects GF119 packs, GF117 GPC_1, GF100 ZCULL, GF119 ICMD/MTHD, GF108 attribute and unknown callbacks, and GF100 buffer/floorsweep/ROP helpers.

## Dependencies
Depends on `ctxgf100.h`. It reuses GF108 callbacks and GF110 method tables, and exports arrays later consumed by GF117.

## Integration Points
Used by GF119 GR engines and by related low-end Fermi derivatives that borrow GF119 table fragments. It integrates into the same GF100 golden context generation pipeline.

## Risks
Method pack composition mixes GF108, GF110, GF100, and GF119 class tables; incorrect class/table pairing can break object initialization. The inherited GF108 attribute sizing must remain valid for GF119 hardware. Large literal table maintenance carries high regression risk.

## Test/Build Signals
Build signals include successful linkage of GF108/GF110 dependencies and exported GF119 arrays. Runtime signals include successful GF119 context creation, class method initialization, and stable rendering/context-switch behavior.
