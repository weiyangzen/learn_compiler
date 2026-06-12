# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgp100.c

## Purpose
Implements the Pascal GP100 VMM backend. It introduces version-2 PTE/PDE layout, PFN mapping/unmapping, sparse entries, compression-tag line handling, replayable fault methods, and multi-level page tables.

## Important APIs/Data Structures
Key exports include `gp100_vmm_valid`, `gp100_vmm_mthd`, `gp100_vmm_flush`, `gp100_vmm_join`, `gp100_vmm_new_`, `gp100_vmm_new`, and descriptor arrays `gp100_vmm_desc_16/12`. Descriptor callbacks support MEM/DMA/SGL/PFN plus PFN clear/unmap.

## Control Flow
Mapping writes either 64-bit PTEs or 128-bit PD0 entries. PFN mapping converts system PFNs through DMA mapping, marks VRAM/system aperture bits, and later clears/unmaps DMA-backed entries. Validation parses `gp100_vmm_map_v0`, optionally delegates to `.valid2`, handles kind fallback/compression behavior, and emits `map->type`. Fault replay/cancel methods issue GF100-style invalidates after argument translation and optional GR context checks.

## Dependencies
Depends on GF100 unmap/part/aperture/invalidate/join helpers, FB, timer, GR context-switch helpers, NVIF GP100 ABI headers, DMA APIs, and optional GSP-RM state for compression handling.

## Integration Points
Base for GP10B, GV100, TU102, and GH100 constructors. Exposes VMM methods for user fault replay/cancel ABI.

## Risks
PFN DMA lifecycle must be balanced or system pages leak mappings. Fault cancel pauses GR context switching and depends on instance-pointer translation. Compression behavior changes when GSP-RM is present.

## Test/Build Signals
Build requires GF100 helpers and GR symbols. Runtime signals include PFN map/unmap stress, replay/cancel ioctls, sparse mappings, compression on GSP-RM devices, and no DMA mapping warnings.
