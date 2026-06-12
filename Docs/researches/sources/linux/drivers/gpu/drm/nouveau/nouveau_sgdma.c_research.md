# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_sgdma.c

## Purpose
`nouveau_sgdma.c` implements Nouveau's scatter-gather TTM backend for system memory backing BOs.

## Important APIs/Data Structures
`struct nouveau_sgdma_be` embeds `struct ttm_tt` as its first member and stores the associated `struct nouveau_mem`. Public functions are `nouveau_sgdma_create_ttm()`, `nouveau_sgdma_bind()`, `nouveau_sgdma_unbind()`, and `nouveau_sgdma_destroy()`.

## Control Flow
Creation selects TTM caching based on forced coherence and AGP presence, allocates the backend, and initializes `ttm_sg_tt`. Bind is idempotent; it constructs host NVIF memory from the TTM pages/sg-list and maps it into the kernel client VMM for pre-Tesla hardware. Unbind finalizes the NVIF memory and clears the pointer. Destroy finalizes the embedded TTM TT and frees the wrapper.

## Dependencies
It depends on Linux paging/slab, DRM TTM TT, `nouveau_mem`, `nouveau_ttm`, `nouveau_bo`, and device family/AGP state from `nouveau_drm`.

## Integration Points
TTM BO population/binding calls these functions through the Nouveau BO driver and TTM header declarations. `nouveau_mem_host()` and `nouveau_mem_map()` perform the NVIF work.

## Risks
The first-field layout requirement is called out in a comment and must be preserved. Pre-Tesla bind maps into the client VMM immediately, so teardown must call `nouveau_mem_fini()` on bind failures and unbind. Caching selection affects CPU/GPU coherency.

## Test/Build Signals
Runtime signals include successful TT-backed BO allocation, imported SG BO binding, pre-Tesla GART mappings, and clean unbind/destroy under eviction and BO release.
