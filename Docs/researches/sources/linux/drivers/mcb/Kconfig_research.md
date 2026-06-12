# Research: sources/linux/drivers/mcb/Kconfig

## Purpose
This Kconfig file defines configuration entries for MEN Chameleon Bus support and its carrier drivers. It gates the core MCB bus framework and optional PCI/LPC carrier discovery.

## Important APIs/Data Structures
The relevant symbols are `MCB`, `MCB_PCI`, and `MCB_LPC`. `MCB` is a tristate menuconfig depending on `HAS_IOMEM`. `MCB_PCI` is a tristate carrier driver depending on `PCI`. `MCB_LPC` is a tristate non-PCI carrier driver under the `MCB` menu.

## Control Flow
Kconfig flow is hierarchical: the `MCB` menu must be enabled before carrier choices appear. If `MCB_PCI` is enabled, the PCI carrier object can build. If `MCB_LPC` is enabled, the DMI/platform LPC carrier can build.

## Dependencies
The core dependency is MMIO support via `HAS_IOMEM`. PCI carrier support adds a `PCI` dependency. The LPC carrier has no explicit bus dependency beyond `MCB`, because it creates platform devices from DMI matches.

## Integration Points
This file integrates with `drivers/mcb/Makefile`, where the selected symbols map to `mcb.o`, `mcb-pci.o`, and `mcb-lpc.o`. It also affects downstream MCB device drivers by controlling whether the bus type is registered.

## Risks
If `MCB` is disabled, carrier drivers and MCB child drivers cannot bind. If `MCB_LPC` is enabled on unsupported systems, its DMI check returns `-ENODEV`, so module load may be intentionally inert.

## Test/Build Signals
Expected build outputs are `mcb.ko`, `mcb-pci.ko`, and `mcb-lpc.ko` when the corresponding symbols are modules. A configuration test should verify `MCB_PCI` is hidden without `PCI` and both carriers are hidden until `MCB` is selected.
