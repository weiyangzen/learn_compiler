# Research: sources/linux/drivers/of/of_kunit_helpers.c

## Purpose
`of_kunit_helpers.c` provides test-managed helpers for OF KUnit tests. It skips tests that cannot run without an OF root, wraps overlay application/removal in KUnit cleanup actions, and wraps node reference release as a managed test resource.

## Important APIs/Data Structures
- `of_root_kunit_skip()` skips tests when ACPI boot on arm64 or riscv leaves `of_root` unpopulated.
- `of_overlay_fdt_apply_kunit()` applies an overlay and registers automatic removal when overlay and early flat-tree support are enabled.
- `of_node_put_kunit()` registers a managed `of_node_put()` action.
- `KUNIT_DEFINE_ACTION_WRAPPER()` creates the action wrapper for node puts.

## Control Flow
Tests call `of_root_kunit_skip()` during init or setup before using global OF state. Overlay tests allocate storage for the overlay changeset ID with `kunit_kmalloc()`, apply the overlay through `of_overlay_fdt_apply()`, copy the ID, and register `of_overlay_remove()` as a cleanup action using `kunit_add_action_or_reset()`. Node tests can call `of_node_put_kunit()` after obtaining a reference; if resource allocation fails, the helper marks the test failed.

## Dependencies
The file depends on KUnit core and resource APIs, OF core, OF FDT and overlay APIs, and `of_private.h` for the skip helper declaration. Overlay-specific code is compiled only with both `CONFIG_OF_OVERLAY` and `CONFIG_OF_EARLY_FLATTREE`.

## Integration Points
KUnit tests in `of_test.c` and other OF suites use these helpers to avoid leaking overlays or node references. The overlay helper integrates dynamic tree changesets, flat overlay blobs, and KUnit lifecycle cleanup.

## Risks
The overlay helper assumes the applied overlay ID remains valid until cleanup. If `of_overlay_fdt_apply()` succeeds but registering cleanup fails, `kunit_add_action_or_reset()` immediately runs the cleanup, which is the desired behavior. Tests that skip due to missing `of_root` must call the skip helper before dereferencing OF globals.

## Test/Build Signals
This file is itself test infrastructure. Build signals are module exports and conditional overlay compilation. Runtime signals are KUnit skips, failures to allocate managed resources, and automatic cleanup of overlays and node references at test teardown.
