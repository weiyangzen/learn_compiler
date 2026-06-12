# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_ttm.c

## Purpose
`nouveau_ttm.c` initializes and finalizes Nouveau's TTM memory manager, including VRAM and GART resource managers for different GPU generations and AGP configurations.

## Important APIs/Data Structures
It defines `nouveau_vram_manager`, `nouveau_gart_manager`, and `nv04_gart_manager` resource-manager function tables. Public lifecycle functions are `nouveau_ttm_init()` and `nouveau_ttm_fini()`. Internal helpers create/free VRAM and GTT managers, initialize host/VRAM MMU memory types, and bridge resource manager callbacks to `nouveau_mem`.

## Control Flow
Initialization selects coherent/non-coherent host memory types, optional kind-capable host types, and a VRAM memory type on Tesla+ non-SOC devices. It records AGP bridge data, initializes the TTM device with DMA pool flags based on MMU limits, sets available VRAM from device info, reserves/write-combines BAR1, initializes the VRAM manager, adds an MTRR WC mapping, sets GART size from either client VMM limit or AGP, initializes the GTT manager, and initializes IO reserve tracking. Finalization tears down VRAM/GTT managers, finalizes TTM, removes MTRR, and frees BAR1 WC reservation.

## Dependencies
It depends on Linux memory type helpers, DRM TTM range/resource managers, DRM cache/SWIOTLB helpers, `nouveau_bo_driver`, `nouveau_mem`, NVIF MMU memory type queries, NVKM device/PCI/AGP/BAR1 access, and core Nouveau state.

## Integration Points
BO allocation, validation, migration, SGDMA binding, and GEM memory accounting depend on the managers set up here. `nouveau_mem.c` implements the actual resource backing used by custom managers.

## Risks
Several error paths in init return after partial setup; caller teardown must handle partially initialized state or the code must be extended carefully. Manager choice differs for Tesla+, NV04 non-AGP, and AGP paths. BAR1 write-combining and MTRR setup must match device resources to avoid cache attribute conflicts.

## Test/Build Signals
Runtime signals include logged VRAM/GART MiB values, successful TTM BO driver initialization, VRAM/GART BO allocation on supported generations, clean eviction during manager fini, and no cache/MTRR warnings on load/unload.
