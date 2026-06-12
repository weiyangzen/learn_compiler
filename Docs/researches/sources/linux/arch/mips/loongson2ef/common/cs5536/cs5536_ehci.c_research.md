# Research: sources/linux/arch/mips/loongson2ef/common/cs5536/cs5536_ehci.c

## Purpose
- Implements PCI configuration-space emulation for the CS5536 EHCI USB controller.

## Important APIs/Data Structures
- `pci_ehci_write_reg()` maps PCI config writes into USB, GLIU, GLCP, and SB MSR updates.
- `pci_ehci_read_reg()` synthesizes the standard PCI config header plus EHCI-specific legacy and frame-adjust registers.

## Control Flow
- Writes update command bits, clear parity errors, support BAR probing/programming, and manipulate EHCI legacy SMI and frame-adjust fields inside the USB MSRs.
- Reads reconstruct vendor/device IDs, command/status, class revision, BAR state, interrupt routing, and the EHCI legacy status/control fields.

## Dependencies
- Depends on the CS5536 USB/GLIU/GLCP/SB MSR definitions and PCI register constants.

## Integration Points
- Allows Loongson systems to present a plausible EHCI PCI function backed by CS5536 MSR state.

## Risks
- Incorrect BAR or legacy-SMI handling can break USB enumeration or generate hard-to-diagnose interrupt behavior.

## Test/Build Signals
- Practical validation is correct EHCI PCI enumeration and functional USB controller behavior.
