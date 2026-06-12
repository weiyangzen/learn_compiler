# Research: sources/linux/drivers/net/can/esd/Kconfig

## Purpose
Kconfig entry for esd electronics gmbh CAN-PCI(e)/402 family support based on the ESDACC CAN controller.

## Important APIs/data structures
`CONFIG_CAN_ESD_402_PCI` is a tristate option depending on `PCI` and `HAS_DMA`. The help text describes supported form factors and module naming.

## Control flow
No runtime control flow exists. The selected symbol controls whether the ESDACC PCI driver objects are built.

## Dependencies
The option requires PCI support and DMA capability because the driver uses PCI resources, coherent DMA bus-master message buffers, and IRQ/MSI setup.

## Integration points
The symbol feeds `esd/Makefile`, which links `esdacc.o` and `esd_402_pci-core.o` into the `esd_402_pci` module.

## Risks
Dependency omissions would allow invalid builds on systems without PCI or coherent DMA support. The option only exposes the 402 PCI family, not a generic ESDACC bus abstraction.

## Test/build signals
Build validation is enabling `CONFIG_CAN_ESD_402_PCI=m` or built-in and confirming the `esd_402_pci` object links with CAN dev helpers.
