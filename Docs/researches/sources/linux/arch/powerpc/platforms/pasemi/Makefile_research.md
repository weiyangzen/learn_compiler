# Research: sources/linux/arch/powerpc/platforms/pasemi/Makefile

## Purpose
Specifies the PA Semi platform object inventory and its optional feature-driven additions. It is the build manifest for the PWRficient platform directory.

## Important APIs/Data Structures
Always builds `setup.o`, `pci.o`, `time.o`, `idle.o`, `powersave.o`, `iommu.o`, `dma_lib.o`, and `misc.o`, while `gpio_mdio.o` depends on `CONFIG_PPC_PASEMI_MDIO` and `msi.o` on `CONFIG_PCI_MSI`. These lines define which platform subsystems are always present versus feature-gated.

## Control Flow
Once Kconfig is resolved, kbuild includes the base PA Semi platform objects and conditionally adds MDIO or MSI support. This directly determines whether runtime code paths referenced by the machine descriptor or PCI host bridges are available.

## Dependencies
Depends on the local PA Semi Kconfig symbols and standard kbuild expansion. The base object list assumes a relatively feature-rich default platform with custom PCI, DMA, IOMMU, and idle behavior always linked.

## Integration Points
Binds together the machine descriptor (`setup.o`), platform PCI path (`pci.o`), DMA/IOMMU support, power management code, and optional device support. The manifest mirrors how central the platform-specific infrastructure is on PA Semi systems.

## Risks
Because many platform services are always built, accidental removal of a base object can cripple boot or DMA behavior broadly. Optional object misgating can also create subtle runtime feature gaps, especially for MSI or MDIO.

## Test/Build Signals
The main signal is the resulting object set under different configuration combinations. Successful links with and without `CONFIG_PPC_PASEMI_MDIO` and `CONFIG_PCI_MSI` confirm the conditional wiring.
