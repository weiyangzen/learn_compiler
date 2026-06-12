# Research: sources/linux/drivers/resctrl/test_mpam_devices.c

## Purpose

This file contains KUnit tests for selected internal MPAM device-driver behavior. It is intended to be included directly into `mpam_devices.c` under `CONFIG_MPAM_KUNIT_TEST`, allowing tests to call static functions such as feature merging, property mismatch sanitization, and bitmap reset helpers.

## Important APIs/Data Structures

- `test__props_mismatch()` validates that `__props_mismatch()` sanitizes all fields in `struct mpam_props`.
- Fake global hierarchy objects model one class, two components, two vMSCs, two MSCs, and two RIS entries.
- `reset_fake_hierarchy()` reinitializes fake objects and list heads between scenarios.
- `test_mpam_enable_merge_features()` exercises how RIS/vMSC/component/class feature merging behaves for overlapping, non-overlapping, incompatible, aliased, and non-aliased resources.
- `test_mpam_reset_msc_bitmap()` validates `mpam_reset_msc_bitmap()` writes all-ones masks for several widths.
- `mpam_devices_test_suite` registers three test cases.

## Control Flow

The fake hierarchy setup creates a controlled list topology without real hardware. `test_mpam_enable_merge_features()` repeatedly constructs specific tree shapes, sets feature bits and width fields on fake RIS, calls `mpam_enable_merge_features()`, and checks the resulting class or vMSC properties.

`test__props_mismatch()` fills a child properties struct with `0xff`, calls `__props_mismatch()` in alias and non-alias modes, and checks that the child/parent comparison leaves no unexpected unsanitized fields. This catches newly added `mpam_props` fields that are not handled.

`test_mpam_reset_msc_bitmap()` allocates fake MMIO memory, initializes enough MSC state and locking to satisfy assertions, calls `mpam_reset_msc_bitmap()` for widths 0, 1, 16, 32, and 33, and verifies the expected 32-bit words under `MPAMCFG_CPBM`.

## Dependencies

The tests depend on KUnit, static internals of `mpam_devices.c`, list primitives, fake `struct platform_device`, and register offsets from `mpam_internal.h`. They rely on inclusion into the implementation file rather than external linkage.

## Integration Points

`mpam_devices.c` includes this file when `CONFIG_MPAM_KUNIT_TEST` is enabled. The companion Kconfig entry requires `KUNIT=y` or `KUNIT_ALL_TESTS`. The tests provide regression coverage for logic used during MPAM enable and hardware reset programming.

## Risks

- Because the tests include implementation internals, they are sensitive to static function renames and structure layout changes.
- Fake MSCs do not exercise real CPU accessibility, IRQ, ACPI, or MMIO ordering behavior.
- `PACKED_FOR_KUNIT` changes `struct mpam_props` packing under test configuration to make missing sanitization easier to detect; this differs from normal production layout.
- The feature-merge scenarios are broad but do not cover every MPAM feature bit or every quirk path.

## Test/Build Signals

With `CONFIG_MPAM_KUNIT_TEST=y`, the suite name is `mpam_devices_test_suite` and test cases are `test_mpam_reset_msc_bitmap`, `test_mpam_enable_merge_features`, and `test__props_mismatch`. Passing tests indicate feature merging and bitmap reset behavior match the expected internal model, but they do not validate full driver probe or resctrl integration.
