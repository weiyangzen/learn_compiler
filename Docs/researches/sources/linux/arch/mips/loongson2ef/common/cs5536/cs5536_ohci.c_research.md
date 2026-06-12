# Research: sources/linux/arch/mips/loongson2ef/common/cs5536/cs5536_ohci.c

## Purpose
- Implements the CS5536 OHCI virtual PCI configuration block by translating config-space reads and writes into southbridge MSR accesses.

## Important APIs/Data Structures
- `pci_ohci_write_reg()` updates `PCI_COMMAND`, status, BAR0, and interrupt routing through `_rdmsr()` and `_wrmsr()` sequences.
- `pci_ohci_read_reg()` synthesizes vendor/device IDs, class/revision, BAR probing behavior, and interrupt metadata for the emulated function.

## Control Flow
- Both entry points are switch-based decoders keyed by PCI register offset; BAR writes also program GLIU windowing, and BAR mask reads latch via `SOFT_BAR_OHCI_FLAG`.

## Dependencies
- Relies on `cs5536.h` and `cs5536_pci.h` register macros plus CPU MSR helpers; it assumes the surrounding CS5536 VSM layer calls it only for the OHCI function.

## Integration Points
- Used indirectly by `cs5536_pci.c` when Linux enumerates the CS5536 southbridge as a multifunction PCI device.

## Risks
- Incorrect BAR or interrupt programming can break USB host discovery; the emulation is register-selective, so unsupported config offsets silently return defaults.

## Test/Build Signals
- Built as part of the Loongson 2E/2F common southbridge support; useful signals are successful PCI enumeration of the OHCI function and working USB interrupts.
