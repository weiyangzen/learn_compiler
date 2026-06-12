# Research: sources/linux/drivers/iommu/riscv/Makefile

## Purpose
`riscv/Makefile` maps the RISC-V IOMMU Kconfig choices to object files. It keeps the shared implementation and platform front-end in the core build and adds the PCI front-end only when configured.

## Important APIs/Data Structures
- `obj-y += iommu.o iommu-platform.o` builds the common RISC-V IOMMU implementation and platform-device front-end when this directory is selected by the parent build.
- `obj-$(CONFIG_RISCV_IOMMU_PCI) += iommu-pci.o` conditionally builds the PCI front-end.

## Control Flow
There is no runtime control flow here. Build flow is linear: Kbuild includes the directory, always compiles `iommu.o` and `iommu-platform.o` for the enabled driver, and includes `iommu-pci.o` when `CONFIG_RISCV_IOMMU_PCI` evaluates to `y`.

## Dependencies
The Makefile depends on `Kconfig` for `CONFIG_RISCV_IOMMU_PCI` and on the parent `drivers/iommu` build logic to enter the `riscv` subdirectory. The objects themselves depend on generic IOMMU, generic page-table, platform, ACPI/OF, MSI, and optional PCI support.

## Integration Points
`iommu.o` exports `riscv_iommu_init()`, `riscv_iommu_remove()`, and `riscv_iommu_disable()` to the two front-ends declared in `iommu.h`. `iommu-platform.o` handles OF/ACPI platform discovery, while `iommu-pci.o` handles PCI ID discovery when enabled.

## Risks
The unconditional `obj-y` entries assume the directory is only reached when the core option is active. If parent build logic changes, these objects could be built without required Kconfig selects. Keeping platform support always enabled means platform-only dependencies must remain satisfied under all `RISCV_IOMMU` configurations.

## Test/Build Signals
The main signal is object inclusion in the build log. A platform-only configuration should produce `iommu.o` and `iommu-platform.o`. Enabling `CONFIG_RISCV_IOMMU_PCI` should additionally produce `iommu-pci.o` and require PCI MSI symbols to resolve.
