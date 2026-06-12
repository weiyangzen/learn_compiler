# Research: sources/linux/arch/x86/include/asm/probe_roms.h

## Purpose
Declares the x86 helpers for mapping a PCI device's BIOS ROM into kernel virtual space, querying its size, and unmapping it again.

## Important APIs/Data Structures
- `pci_map_biosrom()`, `pci_unmap_biosrom()`, and `pci_biosrom_size()` are the entire public surface.

## Control Flow
This header contains declarations only; callers control when a device ROM is mapped, inspected, sized, and released.

## Dependencies
- Includes: none.
- Externally supplied state or entry points referenced directly: `extern void __iomem *pci_map_biosrom(struct pci_dev *pdev)`, `extern void pci_unmap_biosrom(void __iomem *rom)`, `extern size_t pci_biosrom_size(struct pci_dev *pdev)`.
- Named types declared locally include `struct pci_dev`.
- Callable surface visible from this header includes `pci_unmap_biosrom`, `pci_biosrom_size`.

## Integration Points
- Used by x86 ROM-probing or firmware-extraction paths that need temporary kernel access to PCI option ROM contents.

## Risks
- ROM mapping paths touch device firmware address space directly, so lifecycle mistakes can leak mappings or read stale/disabled ROM windows.

## Test/Build Signals
- Validation comes from PCI ROM-probe code paths rather than special build logic.
