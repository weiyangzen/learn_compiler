# Research: sources/linux/drivers/vfio/pci/ism/Kconfig

## Purpose
This Kconfig file enables the IBM ISM VFIO PCI variant driver.

## Important APIs and Data Structures
It defines `ISM_VFIO_PCI`, depends on `S390`, and selects `VFIO_PCI_CORE`.

## Control Flow
On s390 builds, selecting this tristate causes the local Makefile to build the ISM variant driver.

## Dependencies
The direct dependency is `S390`. Runtime code depends on s390 zPCI low-level load/store instructions and vfio-pci-core.

## Integration Points
The symbol enables userspace support for IBM Internal Shared Memory adapter devices through VFIO while preserving ISM-specific access semantics.

## Risks
The driver is architecture-specific. It should not be offered outside s390 because its C implementation uses zPCI primitives.

## Test and Build Signals
Signals include menu visibility only on s390, successful variant module build, and selection of `VFIO_PCI_CORE`.
