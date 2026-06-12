# Research: sources/linux/tools/testing/selftests/devices/probe/test_discoverable_devices.py

## Purpose
Validates platform-declared USB and PCI devices exist in sysfs and have drivers bound.

## Important APIs/Data Structures
Uses PyYAML, ksft helpers, sysfs scans, find_pci_controller_dirs(), find_usb_controller_dirs(), controller identity helpers for dt-mmio/of-fullname/usb-version/acpi-uid, path_to_dir(), parse_device_tree_node(), count_tests(), and board filename discovery from DT or DMI.

## Control Flow
The script scans available controllers, chooses a matching board YAML, sets the KTAP plan from leaf devices/interfaces, recursively resolves each YAML node to sysfs, then reports device existence and driver-link results.

## Dependencies
Requires Python 3, yaml module, sysfs USB/PCI topology, /proc/device-tree/compatible or DMI id files, and readable board YAML directory.

## Integration Points
Registered by devices/probe Makefile and consumes board YAML files under boards/.

## Risks
No matching board file is a test failure, not a skip. Broad exception handling in firmware-node readers can mask why controller matching failed.

## Test/Build Signals
KTAP results include .device and .driver tests for leaf nodes; failures name missing or ambiguous sysfs paths.
