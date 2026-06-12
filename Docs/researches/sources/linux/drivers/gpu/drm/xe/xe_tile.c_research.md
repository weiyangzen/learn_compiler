# Research: sources/linux/drivers/gpu/drm/xe/xe_tile.c

## Purpose
Implements tile-level allocation and initialization for Xe devices, including GGTT, migration, VRAM, memory IRQ, batch-buffer pools, reclaim pool, sysfs, and local pagemap access.

## Important APIs/Data Structures
Exports `xe_tile_init_early()`, `xe_tile_alloc_vram()`, `xe_tile_init_noalloc()`, `xe_tile_init()`, `xe_tile_migrate_wait()`, and conditionally `xe_tile_local_pagemap()`. It initializes fields in `struct xe_tile`, especially `mem.ggtt`, `mem.vram`, `mem.kernel_vram`, `mem.kernel_bb_pool`, `mem.reclaim_pool`, `memirq`, `pcode`, and `migrate`.

## Control Flow
Early init sets the device/id, allocates GGTT and migrate helpers, and initializes PCODE software state. VRAM allocation creates a per-tile VRAM region for DGFX. Noalloc init applies tile workarounds, creates pagemap cache, initializes TTM VRAM manager if needed, updates the memory-region mask, and creates tile sysfs. Full init initializes memory IRQ and suballocator pools.

## Dependencies
Depends on DRM managed allocation, DRM pagemap utilities, GGTT, migrate, memirq, PCODE, suballocator, SVM pagemap cache, tile sysfs, TTM VRAM manager, VRAM region allocation, and tile workarounds.

## Integration Points
Called from device probe before GT-specific setup. Later BO migration, GGTT, sysfs/debugfs, SVM, and TLB/page reclaim code rely on the initialized tile resources.

## Risks
Initialization is deliberately split so display readout can occur before allocations overwrite inherited VRAM contents; moving allocation across phases can break boot display preservation. DGFX memory-region mask updates must match VRAM manager initialization.

## Test/Build Signals
Probe single-tile and multi-tile devices, integrated and DGFX devices, display readout paths, VRAM manager creation, memirq setup, and pagemap-enabled/disabled builds.
