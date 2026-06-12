# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/gk20a.c

## Purpose
Implements GK20A instance memory on system memory rather than dedicated VRAM, supporting both IOMMU-backed contiguous GPU mappings and DMA API fallback allocations.

## Important APIs/Data Structures
Key structures are `gk20a_instobj`, `gk20a_instobj_dma`, `gk20a_instobj_iommu`, and `gk20a_instmem`. Important functions include target/page/addr/size callbacks, DMA and IOMMU acquire/release/dtor paths, `gk20a_instobj_map`, constructors `gk20a_instobj_ctor_dma` and `gk20a_instobj_ctor_iommu`, `gk20a_instobj_new`, `gk20a_instmem_dtor`, and `gk20a_instmem_new`.

## Control Flow
New allocations round size/alignment to pages, then choose IOMMU mapping when available or DMA coherent-ish memory otherwise. IOMMU allocations allocate pages, DMA-map them, reserve GPU virtual space, map pages into the IOMMU domain, and set an IOMMU address bit. CPU acquire flushes L2 and maps pages with `vmap`; release places mappings on an LRU and invalidates L2. Destruction unmaps CPU/GPU mappings and frees pages or DMA memory.

## Dependencies
Depends on `priv.h`, `core/memory.h`, Tegra device/IOMMU data, LTC cache flush/invalidate helpers, MMU/VMM mapping, Linux DMA API, IOMMU API, and vmalloc mapping helpers.

## Integration Points
Used by Tegra GK20A devices that lack dedicated VRAM/RAM subdevs. It provides `nvkm_instmem_func.memory_new` to higher-level context/channel code needing instance objects.

## Risks
Cache coherency and mapping lifetime are the critical risks. The vmap LRU must not recycle active mappings; IOMMU unmap/free paths must unwind partially constructed objects; DMA fallback may not satisfy requested alignment. The code explicitly limits CPU-mapped instmem to 1 MB.

## Test/Build Signals
Runtime signals include logs selecting IOMMU or DMA API, successful instobj allocation/map/unmap, no LRU leak warnings in dtor, and stable GPU context operation on GK20A.
