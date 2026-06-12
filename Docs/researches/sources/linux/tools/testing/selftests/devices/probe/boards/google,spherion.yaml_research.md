# Research: sources/linux/tools/testing/selftests/devices/probe/boards/google,spherion.yaml

## Purpose
Describes expected discoverable USB and PCI devices for the Google Spherion Chromebook.

## Important APIs/Data Structures
Uses YAML schema with top-level usb-controller and pci-controller entries, dt-mmio identifiers, usb-version, child path, interfaces, and names.

## Control Flow
The probe test selects this file from /proc/device-tree/compatible, finds controllers by MMIO address and USB version, then checks camera/bluetooth USB interfaces and Wi-Fi PCI device binding.

## Dependencies
Requires matching DT compatible string, sysfs uevent OF_FULLNAME/MMIO metadata, USB bus data, and current device topology.

## Integration Points
Serves both as a board definition and as the documented schema example for test_discoverable_devices.py.

## Risks
Board variants or changed hub paths can break path matching; interface lists must stay aligned with actual USB descriptors.

## Test/Build Signals
KTAP tests pass when each declared device exists and has bound drivers for required interfaces.
