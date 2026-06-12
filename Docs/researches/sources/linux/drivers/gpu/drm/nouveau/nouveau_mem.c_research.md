# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_mem.c

## Purpose
`nouveau_mem.c` implements Nouveau's NVIF memory construction, VMM mapping, and TTM resource placement checks.

## Important APIs/Data Structures
Public functions include `nouveau_mem_new()`, `nouveau_mem_del()`, `nouveau_mem_vram()`, `nouveau_mem_host()`, `nouveau_mem_map()`, `nouveau_mem_fini()`, `nouveau_mem_intersects()`, and `nouveau_mem_compatible()`.

## Control Flow
`nouveau_mem_new()` allocates the wrapper and records kind/compression. VRAM construction selects NV50 or GF100 memory constructor arguments, aligns size to page size, and records the physical start page. Host construction chooses coherent or non-coherent MMU memory type, downgrades kind/compression if unsupported, and passes either an SG list or DMA addresses to NVIF. Mapping chooses VMM-class-specific map arguments for NV50/GF100+ or no extra args for NV04. Finalization releases both VMAs and destroys the NVIF memory under the client mutex.

## Dependencies
It depends on TTM resources/TT, `nouveau_bo`, `nouveau_drv`, NVIF MMU/VMM/MEM classes, and per-device memory type arrays initialized by TTM setup.

## Integration Points
TTM managers call the allocation/free and placement helpers. SGDMA calls host construction and mapping. VMM code consumes the NVIF memory and VMA handles.

## Risks
Wrong MMU class/type selection causes `-ENOSYS` or invalid mappings. Host memory kind/compression may be silently cleared or remapped through MMU kind tables, so callers must not assume requested layout survives unchanged. Finalization must only run on constructed memory/VMAs.

## Test/Build Signals
Runtime signals include successful VRAM BO allocation on Tesla+ and host GART binding, correct placement compatibility during eviction, and no warnings from unsupported VMM/MMU classes on supported hardware.
