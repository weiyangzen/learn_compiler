# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_migrate.c

## Purpose
This file implements KFD SVM/HMM page migration between system RAM and GPU VRAM. It supports RAM-to-VRAM migration, VRAM-to-RAM migration, VRAM-to-VRAM migration through RAM, CPU fault migration back to RAM, device page lifecycle hooks, DMA/GART copy setup, SMI migration telemetry, and device memory registration.

## Important APIs/Data Structures
Public APIs are `svm_migrate_to_vram`, `svm_migrate_vram_to_ram`, `svm_migrate_addr_to_pfn`, and `kgd2kfd_init_zone_device`. Internal helpers include GART mapping/copy functions, `svm_migrate_vma_to_vram`, `svm_migrate_ram_to_vram`, `svm_migrate_vma_to_ram`, `svm_migrate_vram_to_vram`, and `svm_migrate_to_ram`. Main data structures include `struct svm_range`, `struct svm_range_bo`, `struct migrate_vma`, `struct dev_pagemap`, `struct amdgpu_ttm_buffer_entity`, DMA fence pointers, and scratch arrays containing source/destination PFNs and DMA addresses.

## Control Flow
RAM-to-VRAM migration validates the page range, locates the target KFD node, reserves VRAM limits, allocates or reuses an SVM VRAM node, then walks VMAs and calls `migrate_vma_setup`. Pages selected for migration are DMA-mapped from system RAM, VRAM destination PFNs are initialized as zone-device pages, SDMA copies run through temporary GART mappings, and `migrate_vma_pages/finalize` completes the move. VRAM-to-RAM migration walks VMAs, selects device-private or coherent pages, allocates locked system pages, copies contiguous VRAM spans back through SDMA/GART, finalizes migration, updates `vram_pages`, and frees VRAM backing when none remain. VRAM-to-VRAM migration first retries full migration to RAM, then migrates the requested range to the target GPU. CPU faults on device pages call `svm_migrate_to_ram`, find the owning process/range, align to range granularity, and migrate back to RAM.

## Dependencies
The file depends on Linux HMM migration APIs, DMA mapping, dev_pagemap operations, amdgpu job/IB/copy/GART helpers, TTM resource cursors, KFD SVM range management, KFD process lookup, SMI event helpers, and amdgpu memory reservation APIs.

## Integration Points
KFD SVM policy code calls the public migration APIs. The MM subsystem calls `svm_migrate_to_ram` through `dev_pagemap_ops`. amdgpu copy engines perform the actual memory movement. SMI receives migration start/end events and per-process page-in/page-out counters are updated through process-device data.

## Risks
Migration correctness depends on strict lifetime handling of pages, DMA mappings, fences, and SVM BO references. Error paths must undo locked pages, zone-device refs, and destination PFNs. GART copy batching assumes contiguous VRAM resource spans and serialized use of the move entity lock. CPU fault handling must avoid recursive migration for the process faulting task. `svm_migrate_vram_to_vram` uses RAM as an intermediate and can fail with `-EDEADLK` if pages remain on the old GPU after retries.

## Test/Build Signals
Build requires `CONFIG_HSA_AMD_SVM` context and compatible HMM/dev_pagemap APIs. Runtime signals include successful HMM registration, SMI migration events, correct page-in/page-out counters, CPU access faults migrating pages back to RAM, GPU prefetch or fault migration to VRAM, clean DMA unmapping, and no leaked SVM BO references during page free.
