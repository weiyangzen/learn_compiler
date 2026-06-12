# Research: sources/linux/drivers/bus/mhi/host/Makefile

## Purpose
Defines how the MHI host stack and optional generic PCI controller objects are composed during Kbuild.

## Important APIs/data structures
- `obj-$(CONFIG_MHI_BUS) += mhi.o`
- `mhi-y := init.o main.o pm.o boot.o`
- `mhi-$(CONFIG_MHI_BUS_DEBUG) += debugfs.o`
- `obj-$(CONFIG_MHI_BUS_PCI_GENERIC) += mhi_pci_generic.o`
- `mhi_pci_generic-y += pci_generic.o`

## Control flow
- Enabling `CONFIG_MHI_BUS` links the core host stack from `init.o`, `main.o`, `pm.o`, and `boot.o`.
- Enabling `CONFIG_MHI_BUS_DEBUG` additionally links `debugfs.o` into the host stack.
- Enabling `CONFIG_MHI_BUS_PCI_GENERIC` builds the generic PCI controller support object.

## Dependencies
- Kbuild and the corresponding Kconfig symbols.
- Source files named in the object lists.

## Integration points
- Couples host Kconfig selections to the concrete implementation units.

## Risks
- Omitted objects would disable host functionality at link time without changing source behavior.

## Test/build signals
- Build signal is correct object linkage based on the selected config symbols.
- No runtime behavior exists in this file.
