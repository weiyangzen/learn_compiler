# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_ttm.h

## Purpose
`nouveau_ttm.h` declares Nouveau's TTM device/resource-manager integration and SGDMA hooks.

## Important APIs/Data Structures
`nouveau_bdev()` converts a `struct ttm_device` back to `struct nouveau_drm`. It declares VRAM/GART resource manager function tables (`nouveau_vram_manager`, `nouveau_gart_manager`, `nv04_gart_manager`), TTM init/fini/global hooks, and SGDMA create/bind/unbind/destroy functions.

## Control Flow
The header provides entry points used by core device setup to initialize/finalize TTM and by TTM backend callbacks to create and bind scatter-gather system memory.

## Dependencies
It depends on TTM device/resource/TT types and the surrounding Nouveau DRM object layout.

## Integration Points
`nouveau_ttm.c` defines the resource managers and device lifecycle, while `nouveau_sgdma.c` implements the SGDMA functions. BO creation and eviction paths consume these declarations through the Nouveau BO driver.

## Risks
`nouveau_bdev()` depends on `ttm.bdev` being embedded in `struct nouveau_drm`. Incorrect manager selection for generation/AGP state would mis-handle BO placement.

## Test/Build Signals
Build signals are successful linkage of TTM manager symbols and SGDMA hooks. Runtime signals include TTM device initialization, VRAM/GART manager availability, and BO allocation/migration.
