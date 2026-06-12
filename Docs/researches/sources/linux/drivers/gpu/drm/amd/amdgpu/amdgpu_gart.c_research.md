# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_gart.c

## Purpose
This file implements common Graphics Aperture Remapping Table management. It allocates/free GART page tables in system RAM or VRAM, maps and unmaps CPU/GPU pages into the GPU aperture, maintains a dummy page for invalid entries, and flushes GPU TLBs after page-table changes.

## Important APIs and Data Structures
Important APIs include `amdgpu_gart_init()`, `amdgpu_gart_dummy_page_fini()`, `amdgpu_gart_table_ram_alloc()`, `amdgpu_gart_table_ram_free()`, `amdgpu_gart_table_vram_alloc()`, `amdgpu_gart_table_vram_free()`, `amdgpu_gart_map()`, `amdgpu_gart_bind()`, `amdgpu_gart_unbind()`, `amdgpu_gart_map_vram_range()`, `amdgpu_gart_map_gfx9_mqd()`, and `amdgpu_gart_invalidate_tlb()`. State lives in `adev->gart` and `adev->dummy_page_addr`.

## Control Flow
Initialization verifies CPU page size, DMA-maps TTM's dummy read page, and computes CPU/GPU page counts from `adev->gmc.gart_size`. RAM-table allocation allocates pages, DMA maps them, wraps them in an SG-backed BO, pins it in GTT, and allocates VMID0 GART backing. VRAM-table allocation creates a kernel BO and initializes PTE memory. Map/bind functions write PTEs using `amdgpu_gmc_set_pte_pde()`, expanding CPU pages into 4 KiB GPU pages. Unbind replaces entries with dummy-page addresses and invalid flags, then flushes TLBs.

## Dependencies
The code depends on TTM BOs and dummy pages, DMA mapping, scatter-gather tables, AMDGPU BO creation/pinning, GMC PTE helpers, reset-domain locking, HDP flush, VM hub TLB flushes, DRM device enter/exit, and optional architecture cache attributes.

## Integration Points
GART setup is used by memory management and VMID0 access to system memory. BO validation and TTM GTT placement rely on GART bind/unbind behavior. GFX9 MQD mapping has special memory-type handling for MQD versus control stack entries.

## Risks
DMA mapping lifetime must match table/free paths; leaks or double unmaps affect system memory. PTE flags are ASIC-sensitive, especially invalid-entry and memory-type bits. `drm_dev_enter()` protects unplug scenarios; bypassing it could access removed hardware. Missing TLB invalidation can leave stale GPU translations.

## Test and Build Signals
Build signals include AMDGPU with TTM and DMA mapping. Runtime signals include GART page counts in dmesg, successful BO placement in GTT, stable GPU access to system-memory BOs, clean unbind during eviction, no DMA mapping warnings on unload, and no VM faults from stale GART mappings.
