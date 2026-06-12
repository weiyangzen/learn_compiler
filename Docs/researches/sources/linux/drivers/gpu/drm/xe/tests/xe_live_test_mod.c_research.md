# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_live_test_mod.c

## Purpose
This module source registers the live Xe KUnit test suites that require real devices or live driver state.

## Important APIs/Data Structures
It declares external suites `xe_bo_test_suite`, `xe_bo_shrink_test_suite`, `xe_dma_buf_test_suite`, `xe_migrate_test_suite`, `xe_mocs_test_suite`, and `xe_guc_g2g_test_suite`, then registers each with `kunit_test_suite()`.

## Control Flow
Module load initializes each listed KUnit suite through KUnit registration. Module metadata identifies author, license, description, and imported KUnit testing namespace.

## Dependencies
It depends on Linux module support, KUnit, and exported suite symbols from the individual live test files.

## Integration Points
The tests Makefile builds this as `xe_live_test.o`. It is the aggregation point for live tests.

## Risks
Missing extern declarations or exports prevent a live suite from registering. Live tests can be slower or hardware-dependent, so aggregation must stay separate from normal fake-device tests.

## Test/Build Signals
Build and module load should expose all listed live suites. Link failures identify missing exported suite symbols.
