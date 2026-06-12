# Research: sources/linux/arch/mips/pci/ops-mace.c

## Purpose
Implements PCI configuration-space access through the SGI MACE bridge used on IP32/O2 systems.

## Important APIs/Data Structures
Exports `struct pci_ops mace_pci_ops`. `mkaddr` constructs the bus/devfn/register address written into `mace->pci.config_addr`. The backend directly uses the `mace` register block and the typed `config_data` views for byte, word, and dword accesses.

## Control Flow
Reads temporarily disable master-abort interrupts, program the config address, read from the appropriate byte/word/dword lane, acknowledge any master abort, and restore the original control register. A special case forces the “ultra” bit in register `0x40` for onboard SCSI devices. Writes simply program the address and store to the correctly swizzled data lane.

## Dependencies
Depends on the IP32 MACE register definitions and global `mace` mapping from `<asm/ip32/mace.h>`.

## Integration Points
Used with the IP32-specific IRQ mapping and host-controller setup elsewhere in the subtree. It is the only config-space access layer for devices behind the MACE bridge.

## Risks
This backend depends on MACE’s byte-lane ordering and explicit master-abort handling. The hard-coded SCSI “ultra” workaround is also platform-specific and easy to lose when refactoring.

## Test/Build Signals
Runtime signals include stable enumeration on O2 systems, correct config byte/word lane behavior, and working onboard SCSI after the synthetic register-bit adjustment.
