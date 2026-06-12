# Research: sources/linux/drivers/of/overlay_test.c

## Purpose
`overlay_test.c` contains KUnit tests for test-managed devicetree overlay application. It verifies that a KUnit overlay can add a node, instantiate the matching platform device, and clean up both the node and device when the test context is cleaned up.

## Important APIs/data structures
The file defines three KUnit test cases: `of_overlay_apply_kunit_apply()`, `of_overlay_apply_kunit_platform_device()`, and `of_overlay_apply_kunit_cleanup()`. It uses the fixture constants `kunit_node_name` and `kunit_compatible` to locate the applied overlay content.

The tests rely on `of_overlay_apply_kunit(test, kunit_overlay_test)`, `of_find_node_by_name()`, `of_node_put_kunit()`, `of_find_device_by_node()`, `bus_find_device()`, and KUnit assertions such as `KUNIT_ASSERT_EQ()` and `KUNIT_EXPECT_PTR_EQ()`.

## Control flow
The first test applies `kunit_overlay_test`, searches the live tree for `kunit-test`, expects a valid node, and drops the node reference.

The second test applies the same overlay, finds the added node, obtains the associated `platform_device` through `of_find_device_by_node()`, and releases the device reference.

The cleanup test creates a local fake KUnit test object, applies the overlay against that fake context, verifies the node and platform device exist, then calls `kunit_cleanup(&fake)`. After cleanup it expects the node lookup and compatible-device lookup to return `NULL`.

## Dependencies
This file depends on KUnit infrastructure, OF KUnit helpers from `<kunit/of.h>`, platform bus/device APIs, and OF platform integration. It conditionally skips cleanup validation when root OF support, `CONFIG_OF_OVERLAY`, or `CONFIG_OF_EARLY_FLATTREE` are unavailable.

## Integration points
The tests validate the behavior of the KUnit-facing overlay helper rather than calling `of_overlay_fdt_apply()` directly. They also indirectly validate that dynamic OF reconfiguration reaches platform-device population, because applying the overlay should create a platform device whose `of_node` matches the new node.

## Risks
The cleanup test uses a fake `struct kunit`, so it is sensitive to KUnit cleanup semantics. Device lookup must balance references with `put_device()`, and node lookup must balance references with `of_node_put()` or KUnit-managed variants. The test skips in configurations lacking required OF overlay infrastructure, so a passing suite may still leave non-KUnit overlay paths covered only by `unittest.c`.

## Test/build signals
The file registers `of_overlay_apply_kunit_suite` through `kunit_test_suites()`. It is a module-style KUnit source with `MODULE_LICENSE("GPL")` and a description. Useful signals are KUnit pass/fail output for the three cases and whether platform-device cleanup leaves any residual device on `platform_bus_type`.
