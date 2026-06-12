# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_pci_test.h

## Purpose
This header declares fake PCI test data structures and helper functions shared by Xe KUnit tests.

## Important APIs/Data Structures
`struct xe_pci_fake_data` carries platform, subplatform, graphics/media IP descriptors, step data, and SR-IOV mode. The header declares `xe_pci_fake_device_init()` and `xe_pci_fake_data_desc()`.

## Control Flow
There is no executable control flow. The structure is populated by generator code and consumed by fake-device initialization.

## Dependencies
It includes Xe platform type definitions and forward-declares `struct xe_device`.

## Integration Points
Fake-device KUnit suites use this header to pass platform parameters and initialize `struct xe_device` instances without hardware.

## Risks
The structure is a shared test contract; field additions require updating generators, descriptors, and tests. Mismatched platform/IP fields can create unrealistic fake devices.

## Test/Build Signals
Build success of `xe_pci.c`, `xe_pci_test.c`, and helper users validates the declarations and struct layout.
