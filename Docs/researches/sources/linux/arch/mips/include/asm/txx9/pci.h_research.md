# Research: sources/linux/arch/mips/include/asm/txx9/pci.h

## Purpose
Defines the shared TXx9 PCI configuration surface, including option flags, the PCI controller allocator, and the error-action enum. It lets board code describe clocking and PICMG-like capabilities without embedding policy into every board file.

## Important APIs/Data Structures
Callable surface: `txx9_alloc_pci_controller`, `txx9_pci66_check`. Key structs: `struct pci_controller`. Key enums: `enum txx9_pci_err_action`. Prominent macros/constants: `TXX9_PCI_OPT_PICMG`, `TXX9_PCI_OPT_CLK_33`, `TXX9_PCI_OPT_CLK_66`, `TXX9_PCI_OPT_CLK_MASK`, `TXX9_PCI_OPT_CLK_AUTO`.

## Control Flow
Runtime behavior is outside the header, but `enum txx9_pci_err_action` and the option bitmask guide how TXx9 PCI setup code reacts to clocks and errors.

## Dependencies
Direct dependencies: `linux/pci.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by TXx9 PCI host bridge bring-up and board code that allocates/configures `pci_controller` instances.

## Risks
Clock-option mismatches or inconsistent error policy can destabilize PCI enumeration and fault recovery.

## Test/Build Signals
Extern or inline entry points exposed here include `txx9_alloc_pci_controller`, `txx9_pci66_check`.
