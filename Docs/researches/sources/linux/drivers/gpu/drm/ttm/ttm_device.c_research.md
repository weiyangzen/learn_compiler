# Research: sources/linux/drivers/gpu/drm/ttm/ttm_device.c

## Purpose
This file manages global and per-device TTM initialization, teardown, hibernation/swapout orchestration, and DMA mapping cleanup for all BOs on a device.

## Important APIs/Data Structures
Exports include `ttm_glob`, `ttm_device_prepare_hibernation()`, `ttm_device_swapout()`, `ttm_device_init()`, `ttm_device_fini()`, and `ttm_device_clear_dma_mappings()`. Internal global state includes `ttm_global_mutex`, `ttm_glob_use_count`, `struct ttm_global ttm_glob`, and `ttm_debugfs_root`.

## Control Flow
`ttm_global_init()` reference-counts global setup, creates debugfs root, sizes pool and TT managers from system memory, initializes global pool/TT managers, allocates a dummy read page with DMA32 fallback, initializes the global device list, and exposes BO count in debugfs. `ttm_device_init()` validates the VMA manager, initializes globals, allocates a workqueue, initializes the system manager and per-device pool, sets VMA/mapping/LRU state, and links into the global device list. `ttm_device_fini()` removes the device, drains/destroys workqueue, disables the system manager, finalizes the pool, and releases globals. Swapout loops managers using TT backing, and hibernation repeats swapout until no more pages move. DMA-clear walks unevictable and manager LRUs, temporarily refs BOs, and unpopulates TT DMA mappings.

## Dependencies
The file depends on TTM pool, TT manager, resource manager, BO swapout/reference helpers, debugfs, workqueues, Linux memory info, DRM VMA offset manager, and device NUMA information.

## Integration Points
Every TTM-using DRM driver initializes this layer before BO allocation. The global pool and TT managers initialized here are consumed by `ttm_pool.c` and TT paths. KUnit helper devices and `ttm_device_test.c` validate the expected lifecycle.

## Risks
Global init/release reference counting must remain balanced across multiple devices. Workqueue draining is critical for delayed BO deletion. `ttm_device_clear_dma_mappings()` removes resources from LRU while dropping locks and must protect against racing BO destruction.

## Test/Build Signals
Direct KUnit coverage comes from `ttm_device_test.c`. BO, pool, resource, and TT tests also depend on successful test-device setup and teardown.
