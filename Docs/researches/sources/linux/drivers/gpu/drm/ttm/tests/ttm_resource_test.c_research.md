# Research: sources/linux/drivers/gpu/drm/ttm/tests/ttm_resource_test.c

## Purpose
This KUnit suite validates generic TTM resource initialization, finalization, manager setup, usage accounting, manager enable/disable state, and system-manager allocation/free behavior.

## Important APIs/Data Structures
The suite uses `ttm_resource_init()`, `ttm_resource_fini()`, `ttm_resource_manager_init()`, `ttm_resource_manager_usage()`, `ttm_resource_manager_set_used()`, `ttm_resource_alloc()`, `ttm_manager_type()`, and `ttm_set_driver_manager()`. Important structures are `struct ttm_resource_test_case`, `struct ttm_resource_test_priv`, `struct ttm_resource`, `struct ttm_resource_manager`, `struct ttm_place`, and `struct ttm_buffer_object`.

## Control Flow
Fixtures create a full test TTM device. Parameterized resource initialization covers system, VRAM, private dummy type, and placement-flag propagation. Tests assert resource size, mem type, placement flags, bus defaults, BO pointer, usage accounting, and LRU insertion. Pinned initialization verifies resources go to the device unevictable list. Finalization checks LRU removal and usage decrement. Manager tests inspect initialized fields and eviction fences. System-manager tests call the manager's alloc/free callbacks and validate resource metadata and LRU/usage cleanup.

## Dependencies
The suite depends on `ttm_kunit_helpers`, TTM resource APIs, BO pinning from the BO core, and KUnit assertions.

## Integration Points
The file checks foundational behavior used by `ttm_bo_validate()`, pool tests, and mock managers. It also validates the system manager installed by TTM device initialization.

## Risks
Tests directly inspect manager LRU lists and usage counters, so they are sensitive to resource-list implementation changes. The dummy manager has an empty function table and exists only to validate generic initialization, not allocation.

## Test/Build Signals
Registered as suite `ttm_resource`. Passing tests signal that resource accounting, LRU placement, and system manager callbacks are consistent.
