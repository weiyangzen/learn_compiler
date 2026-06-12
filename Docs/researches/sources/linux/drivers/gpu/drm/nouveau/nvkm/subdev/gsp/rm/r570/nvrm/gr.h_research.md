# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/gr.h

## Purpose
Defines R570 graphics-control ABI for GR context buffer sizing, GPC/TPC topology queries, workaround initialization, and ZCULL information.

## Important APIs/Data Structures
Important definitions include `NV2080_CTRL_CMD_INTERNAL_STATIC_KGR_GET_CONTEXT_BUFFERS_INFO`, `NV2080_CTRL_INTERNAL_*CONTEXT*_INFO` structures, engine context property IDs, `NV2080_CTRL_CMD_GPU_GET_FERMI_GPC_INFO`, `NV2080_CTRL_CMD_GPU_GET_FERMI_TPC_INFO`, `KGRAPHICS_SCRUBBER_HANDLE_*`, `NV2080_CTRL_CMD_INTERNAL_KGR_INIT_BUG4208224_WAR`, and `NV2080_CTRL_GR_GET_ZCULL_INFO_PARAMS`.

## Control Flow
GR code sends RM controls to size context buffers, query topology masks, initialize scrubber/workaround resources, and retrieve ZCULL layout. The returned masks feed Nouveau's GR topology counters and context setup.

## Dependencies
Depends on `nvrm/nvtypes.h` and on R570 GR implementation helpers that call into the generic RM control path.

## Integration Points
Used by `r570_gsp_get_static_info` through `r570_gr_gpc_mask` and `r570_gr_tpc_mask`, and by R570 GR channel/context setup code.

## Risks
Context buffer definitions are firmware-owned; stale counts or property IDs can produce undersized contexts. Topology-mask decoding errors affect scheduling, performance reporting, and context promotion.

## Test/Build Signals
Build validation is GR RM code compiling against this header. Runtime validation is successful GR context creation, correct GPC/TPC counts, ZCULL query success, and no RM control errors during graphics initialization.
