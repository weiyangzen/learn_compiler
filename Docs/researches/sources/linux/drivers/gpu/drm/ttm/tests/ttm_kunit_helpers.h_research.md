# Research: sources/linux/drivers/gpu/drm/ttm/tests/ttm_kunit_helpers.h

## Purpose
This header declares common fixtures and helper APIs for TTM KUnit tests. It centralizes fake memory type IDs, fake device function tables, test device storage, and initialization/finalization entry points.

## Important APIs/Data Structures
The header defines `TTM_PL_MOCK1` and `TTM_PL_MOCK2` as private memory domains. It declares `extern struct ttm_device_funcs ttm_dev_funcs` and `ttm_dev_funcs_bad_evict`. `struct ttm_test_devices` holds the DRM device, backing Linux device, and optional `ttm_device`. Prototypes cover TTM device initialization, BO fixture creation, placement creation, dummy destruction, and generic suite init/fini helpers.

## Control Flow
The header has no executable control flow. Its declarations support two setup levels: `ttm_test_devices_basic()` for DRM/device allocation only, and `ttm_test_devices_all()` or `ttm_test_devices_all_init()` for tests requiring an initialized `ttm_device`.

## Dependencies
It includes DRM driver and KUnit helper headers plus TTM device, BO, and placement public headers. Consumers must link against `ttm_kunit_helpers.c`.

## Integration Points
This header is included by the BO, BO validation, device, pool, resource, TT, and mock-manager tests. It keeps test memory type values consistent and exposes the fake driver's `ttm_device_funcs` to files that need to compare or replace device callbacks.

## Risks
The mock memory type definitions use offsets from `TTM_PL_PRIV`; if production memory type layout changes, tests relying on these domains may need adjustment. The header exposes helper-level details that tests may couple to directly.

## Test/Build Signals
Compilation failures in this header usually surface across many TTM KUnit files. It is a shared test ABI rather than a standalone suite.
