# Research: sources/linux/arch/mips/pci/ops-gt64xxx_pci0.c

## Purpose
Implements PCI configuration-space access through the GT64xxx/Galileo PCI0 interface.

## Important APIs/Data Structures
Exports `struct pci_ops gt64xxx_pci0_ops`. The core helper `gt64xxx_pci0_pcibios_config_access` programs `GT_PCI0_CFGADDR_OFS` and accesses `GT_PCI0_CFGDATA_OFS` while monitoring `GT_INTRCAUSE_OFS` for aborts.

## Control Flow
Each config cycle clears abort causes, constructs a type-0 or type-1 address inside the Galileo register format, performs a read or write, then checks for master/target aborts. Root-bus slot 31 is rejected because of a documented controller bug. Separate read/write wrappers handle partial-width masking on top of the 32-bit primitive.

## Dependencies
Depends on GT64120 register definitions and MMIO access macros from `<asm/gt64120.h>`.

## Integration Points
Acts as the `pci_ops` backend for systems that use the GT64xxx controller. It plugs directly into the MIPS PCI core and coexists with Cobalt/Malta-style board fixups that also touch Galileo hardware.

## Risks
There is controller-specific special handling for slot 0 accesses and a hard-coded slot-31 bug exclusion. Any change in how the controller presents config data or abort bits would break enumeration broadly.

## Test/Build Signals
Expected signals are correct access to the host bridge at slot 0, clean rejection of absent devices through abort reporting, and no regressions around the slot-31 controller limitation.
