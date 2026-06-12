# Research: sources/linux/drivers/gpu/drm/xe/xe_svm.c

## Purpose
Implements Xe shared virtual memory on top of DRM GPU SVM and DRM pagemap, including page-fault handling, CPU notifier invalidation, VRAM migration, dev_pagemap management, and SVM cleanup.

## Important APIs/Data Structures
Exports VM lifecycle helpers, fault handling, range lookup/page collection/validation, SVM unmap and BO eviction, VRAM allocation, pagemap cache/shrinker creation, pagemap FD lookup, and flush. Core structures are `xe_svm_range`, `xe_pagemap`, `drm_gpusvm`, per-VM pagemap references, page reclaim and TLB invalidation batches, and `drm_pagemap_devmem_ops`.

## Control Flow
Fault-mode VM initialization acquires a pagemap owner, opens tile pagemaps, and initializes DRM GPU SVM with notifier callbacks. MMU notifier invalidation zaps GPU PTEs for affected SVM ranges, records invalidated tile masks, issues TLB invalidations, unmaps DMA pages, and queues garbage collection. Fault handling finds or inserts a range, optionally allocates/migrates to VRAM, gets pages, and rebinds the VM range. Pagemap paths create private device pages for VRAM and copy data between system memory and VRAM in GPU-copy chunks.

## Dependencies
Depends on DRM GPU SVM, DRM pagemap, Linux HMM/dev_pagemap, PCI P2PDMA, Xe BO/VM/PT/migrate/runtime-PM/GT stats/tile/TLB invalidation/TTM VRAM manager code, and module parameters.

## Integration Points
VM creation/close/fini, page fault handlers, BO eviction, user preferred-location attributes, tile VRAM setup, shrinkers, and migration engines all connect through this file.

## Risks
This is a high-concurrency boundary: MMU notifier locks, VM locks, DRM exec validation, runtime PM, migration fences, pagemap references, and garbage-collector work must remain ordered. VRAM migration retries and fallback paths can be expensive, and stale tile_present/tile_invalidated masks can lead to invalid GPU mappings or missed TLB flushes.

## Test/Build Signals
Requires `CONFIG_DRM_XE_GPUSVM` and optionally `CONFIG_DRM_XE_PAGEMAP` for full behavior; stubs build otherwise. Runtime coverage should include SVM VM creation, CPU unmap invalidation, GPU page faults, VRAM preferred location, devmem FD open, BO eviction, close/flush, multi-tile TLB invalidation, and P2P/device-local DMA mapping.
