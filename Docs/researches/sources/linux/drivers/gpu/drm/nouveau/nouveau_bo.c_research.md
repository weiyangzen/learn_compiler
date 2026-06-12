# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_bo.c

## Purpose
Implements Nouveau's TTM buffer-object backend: allocation policy, placement, pinning, CPU mapping helpers, cache synchronization, eviction, migration, VM remapping notifications, BAR mapping reservation, and the `ttm_device_funcs` table exported as `nouveau_bo_driver`.

## Important APIs/Data Structures
The main object is `struct nouveau_bo` from `nouveau_bo.h`, embedded in `struct ttm_buffer_object`. Public APIs include `nouveau_bo_alloc`, `nouveau_bo_init`, `nouveau_bo_new`, pin/map helpers, `nouveau_bo_validate`, `nouveau_bo_fence`, and IO reserve LRU helpers. Internal key callbacks include `nouveau_bo_move`, `nouveau_bo_move_init`, `nouveau_ttm_io_mem_reserve`, `nouveau_ttm_fault_reserve_notify`, and TTM TT populate/bind/unbind/destroy helpers.

## Control Flow
Allocation validates size, tile kind/compression, page-size compatibility, and alignment, then initializes TTM placement. Pinning reserves the BO, validates it into VRAM/GART/CPU domains, pins it, and updates available VRAM/GART accounting. Validation calls TTM then synchronizes non-coherent DMA mappings for device access. Moves bind TT resources, notify GPUVA/VMA mappings, choose null moves, TT unbinds, accelerated copy via a selected channel, or memcpy fallback. After moves, old pre-Tesla tile regions and VM mappings are cleaned up.

## Dependencies
Depends on Linux DMA APIs, TTM, GEM/DRM reservation objects, Nouveau VMM, memory resources, fences, channels, UVMM/GPUVA, AGP support, and nvif memory/object classes. Per-generation copy functions are provided by the `nouveau_bo*.c` files.

## Integration Points
Registered through `nouveau_bo_driver` by Nouveau TTM setup. `nouveau_drm.c` calls `nouveau_bo_move_init` after channels and fence support exist. GEM creation, display dumb buffers, channel push buffers, dmem chunks, and VMA mapping all rely on these helpers.

## Risks
Migration is sensitive to reservation locking, fence waits, and VM map/unmap ordering. Cache sync skips `force_coherent` objects, so wrong coherence detection can corrupt CPU/GPU views. BAR handle exhaustion uses an IO-reserve LRU eviction path that can unmap user mappings. Pre-Tesla tile region reuse relies on fence lifetime. The visible source also contains duplicated-looking lines in some adjacent files, so compile validation is important.

## Test/Build Signals
Build with Nouveau, TTM, PRIME import, AGP enabled/disabled, and SVM/UVMM configurations. Runtime signals include BO allocation, GEM mmap faults, VRAM eviction under pressure, suspend/resume eviction, PRIME import destruction, accelerated move selection logs, and GPUVA debugfs consistency after migrations.
