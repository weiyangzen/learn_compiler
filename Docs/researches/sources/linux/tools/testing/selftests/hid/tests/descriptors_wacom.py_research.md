# Research: sources/linux/tools/testing/selftests/hid/tests/descriptors_wacom.py

## Purpose

`tests/descriptors_wacom.py` is a descriptor data module for Wacom HID selftests. It stores large byte-array report descriptors for several Wacom tablet models and firmware variants so tests can instantiate realistic devices without embedding these descriptors directly in test logic.

## Important APIs/Data Structures

- `wacom_pth660_v145` is a complete descriptor list for one PTH-660 variant.
- `wacom_pth660_v150` copies the v145 descriptor and changes the Report ID 20 usage report count from 13 to 15.
- `wacom_pth860_v145` is the corresponding larger PTH-860 descriptor.
- `wacom_pth860_v150` copies the PTH-860 v145 descriptor and applies the same Report ID 20 report-count update.
- `wacom_pth460_v105` stores the PTH-460 descriptor variant.

Each list is a raw HID report descriptor encoded as integer bytes with inline comments preserving decoded HID item meaning, report IDs, usage pages, logical/physical ranges, report sizes/counts, and collection boundaries.

## Control Flow

The module has no functional control flow beyond list construction and `.copy()` based derivation for the v150 descriptors. Importing it creates the descriptor lists for other tests to consume.

## Dependencies

There are no imports. The practical dependency is on hid-tools and kernel HID parser behavior in consuming tests: the byte arrays must remain syntactically valid HID report descriptors and match expected Wacom model behavior.

## Integration Points

Wacom-specific Python tests in this HID suite import these descriptors to create UHID devices through the shared `BaseDevice`/`UHIDTestDevice` harness. The descriptors are integration fixtures for tablet, pen, pad, touch, feature-report, and HID-BPF report-descriptor handling paths.

## Risks

The data is large and manually maintained, so single-byte edits can silently change descriptor semantics. The derived v150 descriptors rely on correct byte offsets for the report-count patch. Because the file contains data rather than executable validation, errors may only appear later as hid-tools parse failures, missing evdev capabilities, or changed test expectations in Wacom tests.

## Test/Build Signals

Signals are indirect: importing the module must succeed, hid-tools must parse each descriptor used by a test, UHID device creation must succeed, and Wacom tests should observe expected evdev/sysfs nodes and report behavior. There is no standalone build step for this data module.
