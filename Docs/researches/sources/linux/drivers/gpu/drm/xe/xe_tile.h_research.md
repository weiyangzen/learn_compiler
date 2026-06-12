# Research: sources/linux/drivers/gpu/drm/xe/xe_tile.h

## Purpose
Declares tile initialization, VRAM allocation, migrate wait, root-tile, VRAM-region, and local-pagemap helpers.

## Important APIs/Data Structures
The header exposes the tile init phases, `xe_tile_alloc_vram()`, `xe_tile_migrate_wait()`, `xe_tile_is_root()`, `xe_tile_to_vr()`, and `xe_tile_local_pagemap()` or a NULL stub when pagemap support is disabled.

## Control Flow
Device probe calls the staged init APIs in order; consumers use inline helpers to identify root tile and access tile VRAM state.

## Dependencies
Depends on `xe_tile_types.h` and conditionally references `drm_pagemap`.

## Integration Points
Included by tile setup, SVM/pagemap, VRAM, migration, and multi-tile iteration users.

## Risks
`xe_tile_to_vr()` assumes `tile->mem.vram` has been allocated on relevant devices; callers must handle NULL on non-DGFX or before VRAM allocation.

## Test/Build Signals
Compile with `CONFIG_DRM_XE_PAGEMAP` both enabled and disabled. Runtime checks should validate init order and root-tile assumptions.
