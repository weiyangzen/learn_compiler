# Research: sources/linux/include/linux/acpi_viot.h

## Purpose
This header declares ACPI VIOT initialization and device IOMMU configuration helpers for systems that describe virtio/IOMMU topology through VIOT.

## Important APIs/Data Structures
Enabled builds expose `acpi_viot_early_init()`, `acpi_viot_init()`, and `viot_iommu_configure()`. Disabled builds provide no-op init functions and `-ENODEV` device configuration.

## Control Flow
Early boot parses VIOT data, later init completes topology setup, and device probing asks VIOT to configure IOMMU relationships. Without VIOT support, the init calls are harmless and configuration fails.

## Dependencies
It depends on ACPI core, device types, init annotations, and `CONFIG_ACPI_VIOT`.

## Integration Points
Virtio, IOMMU, and ACPI device enumeration paths use this API on VIOT-described platforms.

## Risks
Early versus normal init ordering matters. Callers must treat `-ENODEV` as no VIOT support rather than a fatal device error when appropriate.

## Test/Build Signals
Build enabled/disabled VIOT configs. Runtime signals include VIOT table parsing and correct IOMMU attachment for devices described by VIOT.
