# Research: sources/linux/drivers/gpu/drm/ttm/ttm_bo.c

## Purpose
This is the core TTM buffer-object implementation. It manages BO reference lifetime, resource placement, validation, eviction, pinning, delayed deletion, TT population/destruction, swapout walks, and initial BO setup.

## Important APIs/Data Structures
Important exported APIs include `ttm_bo_move_to_lru_tail()`, `ttm_bo_set_bulk_move()`, `ttm_bo_eviction_valuable()`, `ttm_bo_evict_first()`, `ttm_bo_pin()`, `ttm_bo_unpin()`, `ttm_bo_mem_space()`, `ttm_bo_validate()`, `ttm_bo_init_reserved()`, `ttm_bo_init_validate()`, `ttm_bo_unmap_virtual()`, `ttm_bo_wait_ctx()`, `ttm_bo_swapout()`, `ttm_bo_tt_destroy()`, `ttm_bo_populate()`, and `ttm_bo_setup_export()`. Internal structures include `struct ttm_bo_evict_walk` and `struct ttm_bo_swapout_walk`.

## Control Flow
Validation checks whether the current resource is compatible, rejects moving pinned BOs, allocates resources through placement lists, optionally forces eviction, handles `-EMULTIHOP` by bouncing through temporary placement, and creates a TT when needed. Resource allocation first attempts non-forced placement, then forced eviction through LRU walks, with pipelined eviction fences added to BO reservations. Eviction selects driver-provided eviction placement; no placement triggers BO gutting. Release either cleans resources immediately or resurrects the BO for delayed deletion when fences, SG type, init-on-free, or locking prevent immediate cleanup. Swapout walks TT-backed managers, moves BOs to system if needed, waits idle, calls driver swap notification, and swaps TT pages out.

## Dependencies
The file depends on DMA reservation/fence APIs, TTM resource managers, TT APIs, placement structures, global TTM state, dmem cgroup eviction policy, DRM VMA offset management, workqueues, and driver callbacks in `struct ttm_device_funcs`.

## Integration Points
This file sits between drivers and the TTM resource, TT, pool, VM, and move helpers. `ttm_bo_util.c` supplies move/gutting/LRU-walk helpers called here. `ttm_device.c` calls swapout paths. KUnit tests in `ttm_bo_test.c` and `ttm_bo_validate_test.c` encode many of this file's external behavior.

## Risks
The highest-risk areas are reservation lock ordering, delayed deletion resurrection, WW deadlock propagation, multihop move unwinding, eviction under cgroup limits, and error translation from `-ENOSPC` to `-ENOMEM` depending on allocation flags. Pinning and bulk-move state must remain synchronized under `lru_lock`.

## Test/Build Signals
Direct coverage comes from `ttm_bo` and `ttm_bo_validate` KUnit suites. Swapout behavior is also tested via `ttm_tt` and validation swapout cases. Build failures here usually affect most DRM TTM users.
