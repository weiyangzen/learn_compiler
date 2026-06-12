# Research: sources/linux/drivers/gpu/drm/ttm/tests/ttm_bo_validate_test.c

## Purpose
This KUnit suite stress-tests BO initialization, validation, movement, eviction, swapout, no-placement gutting, and fence handling. It is the broadest behavioral test file for `ttm_bo_validate()` and related allocation/eviction paths.

## Important APIs/Data Structures
Key calls include `ttm_bo_init_reserved()`, `ttm_bo_validate()`, `ttm_bo_reserve()`, `ttm_bo_unreserve()`, `ttm_bo_pin()`, `ttm_bo_swapout()`, `ttm_resource_manager_usage()`, `ttm_mock_manager_init()`, `ttm_bad_manager_init()`, `ttm_busy_manager_init()`, and `ttm_pool_alloc()`. It uses `struct ttm_bo_validate_test_case`, `struct ttm_placement`, `struct ttm_place`, `struct ttm_resource_manager`, `struct ttm_operation_ctx`, mock `dma_fence`, and several fake memory types such as `TTM_PL_VRAM`, `TTM_PL_TT`, `TTM_PL_MOCK1`, and `TTM_PL_MOCK2`.

## Control Flow
The suite begins with initialization cases for device, kernel, and SG BO types in system and mock managers. Validation cases cover system-to-VRAM movement, invalid unknown placement, failed allocation mapping from `-ENOSPC` to `-ENOMEM`, pinned-object rejection, same-placement no-op behavior, fallback placement after a busy or bad desired domain, and multihop VRAM-to-system movement via TT. No-placement tests exercise `ttm_bo_pipeline_gutting()` for signaled and non-signaled fences. Later cases test eviction-fence behavior, swapout into shmem, normal eviction under manager pressure, all-pinned failure, selective eviction of only eligible BOs, cleanup of deleted BOs, busy eviction domains, eviction gutting, and recursive eviction situations.

## Dependencies
The file depends on `ttm_kunit_helpers` for the fake TTM device and move callbacks, `ttm_mock_manager` for GPU-buddy-backed and failing managers, DMA reservation/fence APIs, kthreads and sleep timing for signaling tests, and core resource/placement/TTM headers.

## Integration Points
These tests exercise the integration of `ttm_bo.c`, `ttm_bo_util.c`, resource managers, TT population, pool allocation, driver callbacks in `ttm_device_funcs`, and LRU eviction walks. The mock move callback's multihop behavior mirrors how real drivers request temporary placement during complex moves.

## Risks
The suite relies on exact error translation, bytes-moved accounting, and specific mock-manager capacity layouts. Fence timing tests can expose scheduler sensitivity. The recursive and busy-domain eviction cases are valuable because they protect against reentrant eviction loops and unsuitable eviction targets.

## Test/Build Signals
Registered as suite `ttm_bo_validate` with `ttm_test_devices_all_init`. A passing run signals that BO placement, eviction, fence waits, and mock resource managers remain compatible. Failures are strong indicators of behavioral changes in `ttm_bo_validate()`, `ttm_bo_mem_space()`, or eviction walks.
