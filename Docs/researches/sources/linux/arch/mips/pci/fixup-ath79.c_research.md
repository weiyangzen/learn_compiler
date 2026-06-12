# Research: sources/linux/arch/mips/pci/fixup-ath79.c

## Purpose
Provides the minimal ATH79-specific PCI BIOS hooks for device initialization and IRQ mapping. The implementation is intentionally thin and delegates interrupt lookup to device tree PCI helpers.

## Important APIs/Data Structures
Exports `pcibios_plat_dev_init` and `pcibios_map_irq`, the standard arch PCI hooks expected by the MIPS PCI core. `pcibios_map_irq` calls `of_irq_parse_and_map_pci`.

## Control Flow
`pcibios_plat_dev_init` always returns success without mutating the device. `pcibios_map_irq` receives the discovered device, slot, and interrupt pin, and hands them to OF PCI IRQ parsing to obtain the Linux IRQ.

## Dependencies
Depends on `<linux/pci.h>` and `<linux/of_pci.h>`, plus a device-tree-described PCI topology with usable interrupt routing information.

## Integration Points
Used by ATH79 platform PCI enumeration paths after config-space probing is handled elsewhere. It bridges the generic PCI core and the OF interrupt mapping layer.

## Risks
Functionality depends entirely on correct device-tree interrupt descriptions. There is no platform-side fallback if OF mapping data is missing or wrong.

## Test/Build Signals
Build coverage is straightforward. Runtime validation is successful enumeration of ATH79 PCI devices with correct IRQ assignment from device tree and no platform-specific init failures.
