# Research: sources/linux/drivers/pci/controller/cadence/Makefile

## Purpose
This Makefile builds the Cadence PCIe controller family. It composes common Cadence core, host, and endpoint modules and conditionally adds platform and SoC-specific drivers.

## Important APIs and Data Structures
- `pcie-cadence-mod-y` combines `pcie-cadence-hpa.o` and `pcie-cadence.o`.
- `pcie-cadence-host-mod-y` combines `pcie-cadence-host-common.o`, `pcie-cadence-host.o`, and `pcie-cadence-host-hpa.o`.
- `pcie-cadence-ep-mod-y` builds from `pcie-cadence-ep.o`.
- Object gates are `CONFIG_PCIE_CADENCE`, `CONFIG_PCIE_CADENCE_HOST`, `CONFIG_PCIE_CADENCE_EP`, `CONFIG_PCIE_CADENCE_PLAT`, `CONFIG_PCI_J721E`, `CONFIG_PCIE_SG2042_HOST`, and `CONFIG_PCI_SKY1_HOST`.

## Control Flow
Kbuild creates aggregate module objects for common Cadence, host, and endpoint code from the `*-mod-y` lists, then includes them when their Kconfig symbols are enabled. Platform and SoC-specific objects are added independently according to their selected symbols.

## Dependencies
Dependencies come from `controller/cadence/Kconfig`. The Makefile assumes the hidden core symbols are selected by user-visible host, endpoint, platform, and SoC options, so common module objects are linked before wrappers that need them.

## Integration Points
This file is reached from `drivers/pci/controller/Makefile` when Cadence support is enabled. The objects it builds provide the implementation selected by Cadence Kconfig entries and integrate into the broader PCI controller subsystem.

## Risks
Aggregate object naming and `obj-*` gates must stay synchronized with Kconfig. Using `obj-$(CONFIG_PCIE_CADENCE) = pcie-cadence-mod.o` assigns rather than appends for the core line; adding another object under the same symbol would need care. Missing common object selection would produce unresolved symbols in platform or SoC drivers.

## Test and Build Signals
Build checks should cover common-only, host, endpoint, platform host/endpoint, J721E, SG2042, and SKY1 configurations. Link failures are the strongest signal of hidden-symbol/select drift between Kconfig and this Makefile.
