# Research: sources/linux/arch/mips/loongson2ef/common/cs5536/cs5536_acc.c

## Purpose
- Implements PCI configuration-space emulation for the CS5536 ACC function via MSR accesses.

## Important APIs/Data Structures
- `pci_acc_write_reg()` translates selected PCI config writes into GLIU/GLCP/DIVIL/SB MSR updates.
- `pci_acc_read_reg()` synthesizes PCI config register values from MSR state and fixed IDs.

## Control Flow
- Write handling special-cases PCI command/master enable, parity-status clearing, BAR probing/programming, and interrupt routing setup.
- Read handling composes vendor/device IDs, command/status bits, class/revision, BAR contents, subsystem IDs, ROM pointer, capability list, and interrupt line values from static constants plus live MSR state.

## Dependencies
- Depends on CS5536 MSR access macros and PCI register definitions from the CS5536 support headers.

## Integration Points
- This is part of the virtual support module that makes CS5536 functions appear with coherent PCI config space on Loongson systems.

## Risks
- MSR-to-PCI translation bugs can make the southbridge enumerate incorrectly or route interrupts and BARs to unusable ranges.

## Test/Build Signals
- Validation comes from correct ACC PCI enumeration and functional interrupt/BAR programming.
