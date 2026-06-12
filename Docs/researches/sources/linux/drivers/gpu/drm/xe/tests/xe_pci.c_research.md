# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_pci.c

## Purpose
This file provides fake PCI/platform data generators and fake Xe device initialization helpers for KUnit tests.

## Important APIs/Data Structures
It defines macros `PLATFORM_CASE`, `SUBPLATFORM_CASE`, and `GMDID_CASE`, an array of `struct xe_pci_fake_data` cases, descriptor lookup helpers, name formatting helpers, KUnit parameter generators for fake data, graphics/media IPs, PCI IDs, and live devices, plus exported `xe_pci_fake_device_init()` and `xe_pci_fake_data_desc()`.

## Control Flow
Parameterized generators iterate static platform/IP/PCI lists and produce KUnit descriptions. Fake initialization populates a `struct xe_device` with platform descriptors, fake GMDID reads, tile count probing, graphics/media IP data, and SR-IOV mode according to the selected fake data.

## Dependencies
It depends on KUnit visibility, Xe PCI/platform descriptor data, device types, graphics/media IP tables, and PCI ID lists.

## Integration Points
Other KUnit suites use these generators to test across platforms without hardware and to enumerate live devices when required. `xe_kunit_helpers.c` calls `xe_pci_fake_device_init()`.

## Risks
Fake descriptors can drift from real PCI/platform tables. Description formatting is part of test diagnostics, so incomplete names make failures harder to triage.

## Test/Build Signals
Exports under KUnit visibility must link. Downstream suites using fake-device initialization and parameter generators should compile and enumerate expected platform cases.
