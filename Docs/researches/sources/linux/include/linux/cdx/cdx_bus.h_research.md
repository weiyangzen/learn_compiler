# Research: sources/linux/include/linux/cdx/cdx_bus.h

## Purpose
Declares the public CDX bus interface for controllers, devices, drivers, resource access, reset, bus mastering, and MSI control.

## Important APIs/Data Structures
`struct cdx_controller` stores controller device, private data, MSI domain, ID, registration state, and ops. `struct cdx_device` embeds a device object plus IDs, bus/dev numbers, resources, DMA mask, flags, requestor ID, MSI state, override string, and IRQ lock. `struct cdx_driver` wraps driver callbacks and match table. `struct cdx_device_config` carries controller configuration requests.

## Control Flow
Controllers provide ops for bus enable/disable, scan, and device configuration. Drivers register on the CDX bus, match device IDs, probe/remove devices, and can request reset, bus mastering, or MSI enablement through helpers.

## Dependencies
Includes device, list, module device table, and MSI headers.

## Integration Points
Used by CDX controller drivers, CDX endpoint drivers, driver core matching, MSI infrastructure, resource exposure, and debugfs/sysfs support.

## Risks
Resource count is capped by `MAX_CDX_DEV_RESOURCES`. MSI helpers stub out when generic MSI IRQ support is disabled. Driver override strings are owned by core and must not be modified directly.

## Test/Build Signals
Tests should cover controller registration, bus scanning, driver matching, resource length calculation, reset/master config, MSI enable/disable, and driver-managed DMA behavior.
