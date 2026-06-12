# Research: sources/linux/drivers/gpu/drm/ttm/tests/ttm_kunit_helpers.c

## Purpose
This file provides shared KUnit fixtures for TTM tests. It builds fake DRM/TTM devices, simple TT creation/destruction, BO allocation, placement allocation, dummy destruction, and mock move/eviction behavior used across the test suite.

## Important APIs/Data Structures
Exported helpers include `ttm_device_kunit_init()`, `ttm_device_kunit_init_bad_evict()`, `ttm_bo_kunit_init()`, `ttm_place_kunit_init()`, `dummy_ttm_bo_destroy()`, `ttm_test_devices_basic()`, `ttm_test_devices_all()`, `ttm_test_devices_put()`, `ttm_test_devices_init()`, `ttm_test_devices_all_init()`, and `ttm_test_devices_fini()`. Exported function tables are `ttm_dev_funcs` and `ttm_dev_funcs_bad_evict`. The file defines reusable `ttm_place` and `ttm_placement` objects for system, bad mock, and mock domains.

## Control Flow
`ttm_tt_simple_create()` allocates and initializes a cached `ttm_tt`; `ttm_tt_simple_destroy()` frees it. `mock_move()` handles null/system moves, returns `-EMULTIHOP` for VRAM-to-system migration via TT, and otherwise delegates to memcpy movement. `mock_evict_flags()` chooses system or mock eviction targets based on current domain, while `bad_evict_flags()` forces a bad placement. Device helpers allocate DRM KUnit devices, initialize `ttm_device`, and tear it down. BO helpers initialize GEM objects and attach the test TTM device.

## Dependencies
The file depends on DRM KUnit helpers, GEM object initialization, `ttm_device_init()`, `ttm_bo_move_null()`, `ttm_bo_move_memcpy()`, TT initialization APIs, and KUnit allocation/assertion primitives.

## Integration Points
Nearly every test in this group uses these helpers. The fake `ttm_device_funcs` table is the bridge between high-level BO validation tests and low-level move, eviction, and TT creation paths. The `TTM_PL_MOCK1`/`TTM_PL_MOCK2` domains declared in the header are exercised through these callbacks.

## Risks
Because this file encodes the fake driver's semantics, tests can accidentally verify helper behavior instead of production behavior. The multihop path and bad eviction table are intentionally artificial but must stay aligned with what the BO core expects from real drivers.

## Test/Build Signals
Built as a helper module with exported GPL symbols. Failures in many unrelated TTM KUnit suites can originate here if device setup, BO initialization, or mock move behavior changes.
