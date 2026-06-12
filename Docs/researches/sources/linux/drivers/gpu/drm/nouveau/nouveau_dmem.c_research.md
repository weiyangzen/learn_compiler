# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_dmem.c

## Purpose
Implements Nouveau device-private memory for SVM/HMM on Pascal+ GPUs, including VRAM-backed device pages, migration between system memory and VRAM, CPU-fault migration back to RAM, suspend/resume pinning, and teardown eviction.

## Important APIs/Data Structures
Internal structures include `struct nouveau_dmem_chunk` for a VRAM BO plus `dev_pagemap`, `struct nouveau_dmem` for chunk/free-page lists and migration state, `struct nouveau_dmem_migrate` for copy/clear functions and channel, and `struct nouveau_dmem_dma_info` for mapped system pages. Public functions include `nouveau_dmem_init/fini/suspend/resume`, `nouveau_dmem_migrate_vma`, and `nouveau_dmem_page_addr`.

## Control Flow
Initialization only proceeds on Pascal or newer and binds migration helpers to a suitable TTM copy class. Page allocation takes from free device-private pages or allocates a new 2 MiB chunk backed by a pinned VRAM BO and registered with `memremap_pages`. GPU migration uses HMM `migrate_vma_setup`, copies or clears pages through the DMA copy engine, maps resulting PFNs into the SVM VMM, and finalizes migration after a fence. CPU faults call `migrate_to_ram`, invalidate SVM mappings, DMA-copy VRAM contents back to a system folio, migrate pages, and unmap DMA.

## Dependencies
Depends on HMM/migrate/memremap APIs, DMA mapping, Nouveau SVM/PFN mapping, BO allocation/pinning, channels, fences, and `NVA0B5` DMA copy methods. It also depends on the BO move initialization having created a compatible copy object.

## Integration Points
`nouveau_drm.c` initializes dmem after SVM and acceleration setup, suspends/resumes it around device PM, and finalizes it before SVM/TTM teardown. SVM bind paths call `nouveau_dmem_migrate_vma` to move CPU memory to VRAM-backed private pages.

## Risks
The file comments call out memory-management design debt. Error paths around `migrate_vma_setup` and allocations must free arrays correctly. DMA unmap sizes must match mapped folio sizes. Chunk allocation uses device-private physical address ranges and pinned VRAM BOs; pin failure during resume is only warned. Large folio handling depends on THP and compound migration flags.

## Test/Build Signals
Requires `CONFIG_DRM_NOUVEAU_SVM` and HMM support. Runtime tests should cover SVM migration to VRAM, CPU page fault migration back, THP and base-page paths, suspend/resume with dmem chunks allocated, GPU removal eviction, and Pascal/Turing copy-class selection.
