# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_ttm.c

## Purpose
This file implements Loongson LSDC buffer-object memory management on top of DRM GEM and TTM. It owns placement selection for VRAM, GTT, and system memory, movement/eviction policy, pinning, kernel mapping, creation/destruction of `struct lsdc_bo`, TTM device initialization, and debugfs exposure for the VRAM/GTT managers.

## Important APIs and Data Structures
The main public APIs are `lsdc_bo_create()`, `lsdc_bo_create_kernel_pinned()`, `lsdc_bo_free_kernel_pinned()`, `lsdc_bo_reserve()`, `lsdc_bo_pin()`, `lsdc_bo_unpin()`, `lsdc_bo_kmap()`, `lsdc_bo_clear()`, `lsdc_bo_evict_vram()`, `lsdc_ttm_init()`, and `lsdc_ttm_debugfs_init()`. `lsdc_bo_set_placement()` fills `struct ttm_placement`/`struct ttm_place` arrays in `struct lsdc_bo`. `lsdc_bo_driver` is the `struct ttm_device_funcs` vtable for TT create/populate/destroy, eviction flags, moves, and IO memory reservation.

## Control Flow
Creation aligns the requested size to a page, initializes the embedded GEM object, chooses BO type (`kernel`, SG/imported, or device), sets placement from the requested domain, and calls `ttm_bo_init_validate()`. Pinning optionally validates the BO into the requested domain, increments pinned-size accounting for VRAM or GTT, then calls `ttm_bo_pin()`. Moving rejects pinned BOs, waits for fences, handles null/system/GTT transitions cheaply where possible, and falls back to `ttm_bo_move_memcpy()` for real memory moves. TTM init creates the TTM device, initializes a VRAM range manager from `ldev->vram_size`, initializes a fixed 512 MiB GTT range manager, and registers `lsdc_ttm_fini()` with DRM managed cleanup.

## Dependencies
This code depends on DRM core GEM helpers, DRM PRIME scatter-gather DMA address conversion, DRM managed actions, and TTM range/pool/move APIs. It includes local `lsdc_drv.h` for `struct lsdc_device`, conversion helpers, VRAM base/size, GEM mutex, and pinned-size accounting.

## Integration Points
Higher LSDC GEM, framebuffer, modeset, and ioctl paths use these BO helpers for allocation, pinning, CPU clearing, and GPU offsets. Imported PRIME buffers enter through SG BO creation and external TT population. Debugfs exposes `vram_mm` and `gtt_mm` resource-manager state below the DRM minor root.

## Risks
Pinned-size counters rely on matching pin/unpin transitions and current resource type; leaks or double-unpins would skew memory accounting. `lsdc_bo_clear()` ignores `lsdc_bo_kmap()` failure and then uses `lbo->kptr`, so callers must avoid clearing unmappable objects or this path needs hardening. The fixed 512 MiB GTT size is called out as a current assumption. Shared BOs are rejected for VRAM pinning, so cross-device sharing behavior depends on `sharing_count` being maintained elsewhere.

## Test and Build Signals
Build coverage requires `CONFIG_DRM_LOONGSON` and TTM/DRM GEM support. Runtime signals include DRM logs for VRAM/GTT page counts, move debug messages, debugfs `vram_mm`/`gtt_mm`, successful PRIME import/export paths, BO pin/unpin accounting, and suspend/remove paths that trigger `drmm_add_action_or_reset()` cleanup.
