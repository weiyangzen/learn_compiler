# Research: sources/linux/include/linux/acpi_rimt.h

## Purpose
This header declares ACPI RIMT helpers for RISC-V IOMMU registration and per-device IOMMU ID configuration.

## Important APIs/Data Structures
It exposes `rimt_iommu_register()` under `CONFIG_ACPI_RIMT` and `rimt_iommu_configure_id()` when both IOMMU API and ACPI RIMT are enabled. Stubs return `-ENODEV`.

## Control Flow
IOMMU devices register through the RIMT helper. Device configuration paths pass optional IDs to configure IOMMU linkage. Disabled paths fail explicitly.

## Dependencies
It depends on device types, u32 IDs, `CONFIG_ACPI_RIMT`, and `CONFIG_IOMMU_API`.

## Integration Points
RISC-V ACPI boot/device probing and IOMMU attachment paths use this shim.

## Risks
Callers must handle `-ENODEV`. Firmware ID mismatch can attach a device to the wrong translation context.

## Test/Build Signals
Build signals include RIMT/IOMMU combinations. Runtime signals are successful IOMMU registration and device DMA/IOMMU configuration on ACPI RISC-V systems.
