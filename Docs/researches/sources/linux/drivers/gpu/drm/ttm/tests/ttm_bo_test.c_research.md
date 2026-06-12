# Research: sources/linux/drivers/gpu/drm/ttm/tests/ttm_bo_test.c

## Purpose
This KUnit suite validates basic `ttm_buffer_object` lifetime and reservation behavior. It focuses on WW reservation semantics, unreserve-side LRU movement, bulk-move bookkeeping, finalization with normal and shared reservation objects, and pin/unpin transitions.

## Important APIs/Data Structures
The tests drive `ttm_bo_reserve()`, `ttm_bo_reserve_slowpath()` indirectly, `ttm_bo_unreserve()`, `ttm_bo_fini()`, `ttm_bo_pin()`, `ttm_bo_unpin()`, `ttm_bo_set_bulk_move()`, `ttm_resource_alloc()`, and `ttm_tt_create()`. Local fixtures use `struct ttm_bo_test_case`, `struct ttm_buffer_object`, `struct ttm_resource`, `struct ttm_lru_bulk_move`, `struct dma_resv`, `struct ww_acquire_ctx`, and mock `dma_fence` operations.

## Control Flow
Parameterized reserve tests cover interruptible/non-interruptible and no-wait modes. Dedicated cases check locked-object `-EBUSY`, ticket/no-wait rejection, duplicate WW reservation `-EALREADY`, and injected WW deadlock `-EDEADLK`. A built-in-only threaded case sends a signal to confirm interruptible wait returns `-ERESTARTSYS`. Unreserve tests allocate system resources, reserve/unreserve the BO, and assert LRU tail or unevictable-list placement. Finalization tests release BOs with TT backing and external reservation fences. Pin tests increment `pin_count`, remove resources from bulk moves while pinned, and restore bulk tracking only after the final unpin.

## Dependencies
The suite depends on `ttm_kunit_helpers` for DRM/TTM test devices and BO allocation, DRM VMA/resource helpers, Linux `dma_resv`, WW mutex behavior, KUnit allocation/assertion APIs, timers, kthreads, and optional built-in KUnit execution for signal interruption.

## Integration Points
The file is a direct regression suite for public BO APIs implemented across `ttm_bo.c`, `ttm_bo_util.c`, and resource LRU helpers. Its assertions encode expectations used by higher-level validation tests: reservation locks must propagate WW errors, unreserve must move resources to the correct LRU target, and pinning must make resources unevictable without losing bulk-move state permanently.

## Risks
The deadlock test manipulates WW mutex internals and lockdep state, so it is sensitive to kernel locking implementation changes. The interrupt test is gated to built-in KUnit because it relies on thread signaling and timing. Several tests manually assign `bo->resource` after resource allocation; changes to ownership rules could require fixture updates.

## Test/Build Signals
Registered as suite `ttm_bo` with `kunit_test_suites()`. It uses `ttm_test_devices_init` and `ttm_test_devices_fini`, so failures often indicate regressions in shared test device setup, reservation semantics, LRU ordering, or BO destruction paths.
