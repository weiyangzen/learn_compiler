# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_guc_g2g_test.c

## Purpose
This live KUnit file validates GuC-to-GuC communication across GTs, including default driver allocation and alternative host/tile CTB placement schemes.

## Important APIs/Data Structures
It defines allocation scheme constants `G2G_CTB_TYPE_DEFAULT`, `G2G_CTB_TYPE_HOST`, and `G2G_CTB_TYPE_TILE`, plus `struct g2g_test_payload`. Key functions include `g2g_test_send()`, exported notification handler `xe_guc_g2g_test_notification()`, `g2g_run_test()`, CTB allocation/free/start/stop helpers, flat slot/register helpers, and live entry points `xe_live_guc_g2g_kunit_default()` and `xe_live_guc_g2g_kunit_allmem()`.

## Control Flow
Tests allocate or recreate G2G CTBs, register every non-identity GT pair/type, send ordered sequence-numbered payloads from each GuC to each other GuC, wait for asynchronous G2H notifications, and verify the per-pair sequence array. Cleanup stops/deregisters channels and frees CTBs.

## Dependencies
It depends on live Xe devices, KUnit actions, GuC CT send paths, GuC G2G register/allocation APIs, BO allocation, runtime PM, and PCI live-device generators.

## Integration Points
The file exports `xe_guc_g2g_test_suite` for the live test module and provides a notification function intended to be called from GuC G2H notification handling.

## Risks
The test is asynchronous and live-hardware dependent, with risks around notification timeout, runtime PM, CTB allocation topology, and route registration. It deliberately replicates allocation logic to catch changes in driver strategy, so duplication can drift.

## Test/Build Signals
Suite name is `xe_guc_g2g`. Passing signals include all non-identity GT pairs reaching the final sequence number, no outstanding notification count, and successful default/all-memory CTB allocation modes.
