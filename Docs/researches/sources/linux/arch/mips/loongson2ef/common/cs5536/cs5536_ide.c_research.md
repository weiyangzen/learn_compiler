# Research: sources/linux/arch/mips/loongson2ef/common/cs5536/cs5536_ide.c

## Purpose
- Implements PCI configuration-space emulation for the CS5536 IDE function.

## Important APIs/Data Structures
- `pci_ide_write_reg()` handles command/status, cache-line size, BAR4, and multiple IDE timing/power-management config registers.
- `pci_ide_read_reg()` reconstructs the PCI header and IDE-specific config words from IDE/GLIU/GLCP/SB MSRs.

## Control Flow
- Write paths update bus-master enable, parity status, cacheline metadata, BAR probing/programming, flash-signature handling, and IDE timing/power configuration registers.
- Read paths expose the synthesized PCI identity/header plus the current IDE configuration, DTC, CAST, ETC, and PM values.

## Dependencies
- Depends on CS5536 IDE and southbridge MSR definitions plus PCI config helpers.

## Integration Points
- Forms the IDE portion of the CS5536 virtual support module so legacy storage can enumerate through standard PCI config mechanisms.

## Risks
- Timing-register translation is especially sensitive because wrong values can produce flaky or slow IDE operation without obvious errors at enumeration time.

## Test/Build Signals
- Correct PCI enumeration and stable IDE controller behavior are the meaningful signals.
