# Research: sources/linux/drivers/iommu/riscv/Kconfig

## Purpose
`riscv/Kconfig` exposes build-time options for the RISC-V IOMMU driver family. It selects the generic IOMMU and page-table infrastructure required by the shared RISC-V implementation and conditionally enables the PCI transport.

## Important APIs/Data Structures
- `config RISCV_IOMMU` is the primary boolean option for RISC-V IOMMU architecture support.
- `config RISCV_IOMMU_PCI` is a derived boolean enabled when the core driver and PCI MSI support are present.
- The selected dependencies are not C APIs, but they define the available kernel interfaces: `IOMMU_API`, `GENERIC_PT`, `IOMMU_PT`, and `IOMMU_PT_RISCV64`.

## Control Flow
When `RISCV_IOMMU` is enabled, the Makefile builds the shared implementation and platform front-end. The option defaults to `RISCV`, depends on `GENERIC_MSI_IRQ`, and requires either a RISC-V target or compile-testing plus 64-bit support. If the core option is set and `PCI_MSI` is available, `RISCV_IOMMU_PCI` becomes enabled and the PCI front-end is built.

## Dependencies
The configuration depends on 64-bit builds, generic MSI IRQ support, and either native RISC-V or `COMPILE_TEST`. The selected generic page-table features are required by `iommu.c`, which imports `GENERIC_PT_IOMMU` and uses `pt_iommu_riscv_64_*` APIs.

## Integration Points
The option integrates the RISC-V IOMMU architecture driver with the Linux IOMMU menu and the local `drivers/iommu/riscv/Makefile`. It also decides whether `iommu-pci.c` participates in the build; `iommu-platform.c` is built with the core object whenever `RISCV_IOMMU` is enabled.

## Risks
Because `RISCV_IOMMU` is a bool defaulting to `RISCV`, configuration mistakes can pull the driver into all 64-bit RISC-V builds even on systems without matching hardware. The PCI sub-option depends on MSI support, matching the PCI code's hard requirement for MSI/MSI-X. Missing generic page-table selects would break the shared implementation at compile time.

## Test/Build Signals
Expected build signal: with `CONFIG_RISCV_IOMMU=y`, `iommu.o` and `iommu-platform.o` build; with `CONFIG_RISCV_IOMMU_PCI=y`, `iommu-pci.o` also builds. Compile-test coverage should validate non-RISC-V 64-bit builds when dependencies are met. Runtime presence is determined later by OF/ACPI platform matches or PCI IDs.
