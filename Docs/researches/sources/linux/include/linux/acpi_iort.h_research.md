# Research: sources/linux/include/linux/acpi_iort.h

## Purpose
This header declares ACPI IORT helpers for interrupt translation, MSI domains, SMMU/PMCG support, IOMMU configuration, reserved-memory Stream IDs, and DMA range discovery.

## Important APIs/Data Structures
Macros decode packed IRQ values and identify software PMCG models. APIs register and look up domain tokens, map MSI IDs, translate ITS physical addresses, locate device IRQ domains, configure platform MSI, fetch RMR SIDs, retrieve DMA ranges, configure IOMMU IDs, and report the max CPU address from IORT.

## Control Flow
Boot/table code builds IORT-derived mappings. Device configuration paths ask IORT to translate device IDs into MSI/IOMMU domains and DMA limits. Disabled builds return identity mappings, `NULL`, `-ENODEV`, or `PHYS_ADDR_MAX`.

## Dependencies
It depends on ACPI core, fwnode handles, IRQ domains, devices, lists, physical addresses, and `CONFIG_ACPI_IORT`.

## Integration Points
ARM64 platform device probing, SMMU drivers, ITS/MSI setup, IOMMU core, and DMA configuration all use these declarations.

## Risks
Identity stubs can hide missing IORT support if callers do not check errors. ID translation and reserved-region handling are firmware ABI-sensitive and affect DMA isolation.

## Test/Build Signals
Build signals include IORT enabled/disabled configurations. Runtime signals include MSI delivery, IOMMU attachment, DMA range limits, and reserved memory region propagation from ACPI IORT tables.
