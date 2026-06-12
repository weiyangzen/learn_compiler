# Research: sources/linux/arch/powerpc/include/asm/isa-bridge.h

## Purpose
Declares early ISA-bridge discovery helpers and a small virtual-address classifier for legacy I/O ranges. It provides PPC64-specific ISA-bridge support while making PPC32 a no-op.

## Important APIs/Data Structures
- `isa_bridge_find_early(struct pci_controller *hose)` and `isa_bridge_init_non_pci(struct device_node *np)` handle early ISA bridge setup on PPC64.
- `isa_vaddr_is_ioport(void __iomem *address)` tests whether a virtual I/O address falls in the reserved ISA I/O aperture.

## Control Flow
- PPC64 platform setup can discover or initialize the ISA bridge early.
- Callers can classify addresses before deciding whether special I/O-port handling is required.
- PPC32 always reports false from `isa_vaddr_is_ioport()`.

## Dependencies
- Depends on PPC64 ISA aperture constants and surrounding PCI/device-tree platform code.

## Integration Points
- Used by legacy I/O handling and early platform PCI/ISA bridge initialization.

## Risks
- Misclassifying an address as ISA I/O or non-I/O would send accesses through the wrong path.
- PPC64-only early setup helpers are timing-sensitive during boot.

## Test/Build Signals
- Compile-time coverage differs between PPC64 and PPC32.
- Runtime validation is indirect through working legacy I/O and successful early ISA bridge discovery.
