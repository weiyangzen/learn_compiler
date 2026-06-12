# Research: sources/linux/arch/mips/pci/fixup-lantiq.c

## Purpose
Provides Lantiq PCI BIOS hooks, delegating PCI interrupt routing to the device-tree PCI IRQ parser.

## Important APIs/Data Structures
Exports `pcibios_plat_dev_init` and `pcibios_map_irq`. `pcibios_map_irq` uses `of_irq_parse_and_map_pci`.

## Control Flow
`pcibios_plat_dev_init` immediately succeeds. `pcibios_map_irq` hands the PCI device identity, slot, and pin to OF PCI IRQ mapping and returns the resulting Linux IRQ.

## Dependencies
Depends on `<linux/of_pci.h>` and a correct Lantiq device-tree description for PCI interrupts.

## Integration Points
Pairs with the Lantiq host-controller and config-space access code in the same folder. It is the interrupt-routing bridge between generic PCI enumeration and OF IRQ domain setup.

## Risks
Like the ATH79 version, it has no non-DT fallback. Any mismatch between board wiring and the DT description directly becomes broken IRQ routing.

## Test/Build Signals
Relevant signals are successful compilation with `CONFIG_LANTIQ` and working PCI device interrupts on DT-described Lantiq systems.
