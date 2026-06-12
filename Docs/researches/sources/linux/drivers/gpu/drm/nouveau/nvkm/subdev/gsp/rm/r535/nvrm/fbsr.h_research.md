# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/fbsr.h

## Purpose
Defines r535 framebuffer save/restore memory-list and internal FBSR control payloads.

## Important APIs/data structures
Includes memory list classes `NV01_MEMORY_LIST_FBMEM` and `NV01_MEMORY_LIST_SYSTEM`, `NVOS02_FLAGS_*` memory allocation fields, `pte_desc`, `rpc_alloc_memory_v13_01`, and controls `NV2080_CTRL_INTERNAL_FBSR_INIT_PARAMS` and `NV2080_CTRL_INTERNAL_FBSR_SEND_REGION_INFO_PARAMS`.

## Control flow
No executable code is present. FBSR code allocates system or FB memory-list objects, then sends init and per-region info controls to RM before suspend.

## Dependencies
Depends on `nvrm/nvtypes.h` and call-site bitfield construction. It is consumed by r535/r570 FBSR implementations.

## Integration points
`r570/fbsr.c` uses `NV2080_CTRL_INTERNAL_FBSR_INIT_PARAMS` and `r535_fbsr_memlist()` to hand RM a system-memory backing list for saved VRAM allocations. r535 shared FBSR helpers use the memory-list definitions.

## Risks
FBSR is sensitive to memory aperture, coherency, page count, and PTE descriptor layout. Size underestimation can lose RM-owned VRAM state across suspend; wrong flags can make saved memory inaccessible to firmware.

## Test/build signals
Build signal is FBSR adapter compilation. Runtime signals are successful suspend/resume without lost BAR/page-table allocations and successful `INTERNAL_FBSR_INIT`/region-info controls.
