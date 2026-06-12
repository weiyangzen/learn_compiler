# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_bo.c

## Purpose
This live KUnit file tests Xe buffer object behavior around flat CCS migration, VRAM eviction/restore, and shrinker pressure.

## Important APIs/Data Structures
Major helpers include `ccs_test_migrate()`, `ccs_test_run_tile()`, `evict_test_run_tile()`, `shrink_test_fill_random()`, `shrink_test_verify()`, and `shrink_test_run_device()`. It uses Xe BO APIs, migration/eviction APIs, VM locking, DMA fences/reservations, and a local `struct xe_bo_link` list wrapper for shrinker testing.

## Control Flow
CCS tests validate a BO, optionally clear it, evict it to system memory, wait on migration fences, inspect CCS backing pages, and write new sentinel values. Eviction tests create VM-bound and externally pinned BOs, evict all BOs, reset/sanitize GTs, restore early and late state, then verify placement. Shrinker tests allocate many BOs, fill random data, invoke memory pressure behavior, and verify contents after restoration.

## Dependencies
It depends on KUnit visibility, iosys maps, random helpers, swap/sysinfo support, Xe KUnit helpers, PCI live-device generators, BO eviction, GT, PCI, PM, and the live test harness.

## Integration Points
The file exports `xe_bo_test_suite` and `xe_bo_shrink_test_suite` for `xe_live_test_mod.c`. It integrates with live hardware enumeration through `xe_pci_live_device_gen_param` and uses `xe_kunit_helper_xe_device_live_test_init`.

## Risks
These are live tests and can be sensitive to platform capabilities, DGFX versus integrated behavior, runtime PM, memory pressure, and fence timeouts. CCS coverage intentionally skips unsupported flat-CCS or xe2+ DGFX cases.

## Test/Build Signals
Suites are `xe_bo` and `xe_bo_shrink`; the shrink suite is marked slow. Passing requires successful BO creation, migration, eviction/restore, placement checks, CCS data preservation/clear, and shrinker data verification.
