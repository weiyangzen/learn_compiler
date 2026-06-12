# Research: sources/linux/drivers/gpu/drm/ttm/tests/ttm_device_test.c

## Purpose
This KUnit suite validates `ttm_device` initialization and teardown. It checks that a TTM device gets core function pointers, workqueue, system memory manager, address-space mapping, global device-list participation, and optional DMA pool setup.

## Important APIs/Data Structures
The tests use `ttm_device_kunit_init()`, `ttm_device_fini()`, `ttm_manager_type()`, `ttm_pool_uses_dma_alloc()`, and the helper device structures from `ttm_kunit_helpers`. Important data structures are `struct ttm_device`, `struct ttm_resource_manager`, `struct ttm_pool`, `struct ttm_pool_type`, and `struct ttm_device_test_case`.

## Control Flow
`ttm_device_init_basic` allocates a device, initializes it, and verifies function table, workqueue, system manager, `use_tt`, `use_type`, manager functions, and DRM inode mapping. `ttm_device_init_multiple` initializes three devices and checks list membership count before teardown. `ttm_device_fini_basic` verifies that finalization marks the system manager unused, leaves the LRU empty, and clears the driver manager slot. `ttm_device_init_no_vma_man` temporarily removes the DRM VMA manager and expects `-EINVAL`. The parameterized pool test runs allocation flag combinations and inspects per-caching/per-order pool type initialization only when coherent DMA allocation is enabled.

## Dependencies
The suite depends on DRM KUnit helper allocation from `ttm_kunit_helpers`, the pool internal flag helpers, TTM resource manager accessors, and normal KUnit allocation/assertion APIs.

## Integration Points
It confirms the contract between `ttm_device.c`, `ttm_module.c`, `ttm_pool.c`, and the test helper function table. The pool flag cases connect device-level allocation flags to per-device `ttm_pool` initialization, while system-manager checks verify `ttm_sys_man_init()` integration.

## Risks
The multiple-device test assumes global device-list bookkeeping remains externally countable from one device's list node. Pool initialization expectations are tied to `ttm_pool_select_type()` behavior: non-DMA allocations use global pools rather than per-device pool types.

## Test/Build Signals
Registered as suite `ttm_device` using `ttm_test_devices_init`. Passing tests show that basic TTM device lifecycle and pool flag plumbing are intact.
