# Research: sources/linux/tools/testing/selftests/devices/probe/boards/Dell Inc.,XPS 13 9300.yaml

## Purpose
Describes expected discoverable PCI and USB devices for the Dell XPS 13 9300 platform.

## Important APIs/Data Structures
Uses YAML controller/device schema with type, path, name, usb-version, interfaces, and nested devices under one PCI controller.

## Control Flow
The probe test selects this file from DMI sys_vendor/product_name, then recursively maps PCI paths such as 14.0 and 1d.0/0.0 plus USB child paths 9 and 10 to sysfs and driver checks.

## Dependencies
Requires the target machine's DMI strings to match the filename and sysfs topology to match the listed PCI/USB paths.

## Integration Points
Consumed by test_discoverable_devices.py through the boards directory staged by the Makefile.

## Risks
Firmware revisions, optional devices, disabled hardware, or path renumbering can cause false failures on similar but not identical Dell systems.

## Test/Build Signals
Each leaf device contributes device and driver/interface checks in KTAP output; missing or unbound listed devices fail.
