# Research: sources/linux/arch/powerpc/include/asm/grackle.h

## Purpose
Declares platform support for the MPC106 "Grackle" northbridge. It is a thin architecture-specific setup hook rather than a full interface.

## Important APIs/Data Structures
- `setup_grackle(struct pci_controller *hose)` is the sole exported function.

## Control Flow
- Board or platform initialization code creates a `pci_controller` and passes it to `setup_grackle()`.
- The actual host-bridge setup logic is out of line.

## Dependencies
- Depends on PowerPC PCI host-bridge definitions from `asm/pci-bridge.h`.

## Integration Points
- Used during early PCI host initialization on systems built around the MPC106/Grackle bridge.

## Risks
- The header exposes no policy checks, so misuse is mostly a platform selection problem.
- Northbridge setup errors would affect all downstream PCI enumeration and DMA.

## Test/Build Signals
- Compile-time coverage is minimal.
- Runtime validation depends on successful PCI host initialization and enumeration on relevant hardware.
