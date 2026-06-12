# Research: sources/linux/drivers/platform/x86/intel/int1092/intel_sar.h

## Purpose
This header defines constants and data structures for the Intel INT1092 SAR driver.

## Important APIs/Data Structures
Constants include DSM command IDs, driver name `intc_sar`, maximum mode/regulatory counts, DSM UUID, SAR event ID, sysfs data name, and per-mode data width. Structures define current mode data (`wwan_device_mode_info`), per-regulatory configuration tables (`wwan_device_mode_configuration`), supported-info metadata, and global driver context (`wwan_sar_context`).

## Control Flow
The header has no executable control flow. It provides the shared schema used by `intel_sar.c` to parse ACPI packages, cache SAR tables, expose sysfs state, and react to ACPI notifications.

## Dependencies
It assumes Linux platform-device and ACPI handle types are visible through the including C file. The fixed maxima constrain allocations and validation.

## Integration Points
`intel_sar.c` includes this header and uses the structures as the ABI between DSM parsing, sysfs, and notification handling.

## Risks
The constants must match firmware DSM expectations. Fixed limits such as `MAX_DEV_MODES` and `MAX_REGULATORY` protect allocation but can reject future firmware formats if the ABI grows.

## Test/Build Signals
Compile-time validation occurs through `intel_sar.c`. Runtime signals include parsed tables fitting within these maxima and sysfs output containing exactly the four fields defined by `wwan_device_mode_info`.
