# Research: sources/linux/arch/microblaze/pci/iomap.c

## Purpose
Implements MicroBlaze PCI/ISA I/O virtual-address classification and `pci_iounmap()` behavior.

## Important APIs/Data Structures
Owns `hose_spinlock`, `hose_list`, exported `isa_io_base`, `pcibios_vaddr_is_ioport()`, `pci_proc_domain()`, and `pci_iounmap()`.

## Control Flow
`pcibios_vaddr_is_ioport()` scans all registered PCI controller hoses under a spinlock and tests whether a virtual address lies within any controller’s I/O port window. `pci_proc_domain()` returns the bus domain number for procfs display. `pci_iounmap()` refuses to unmap ISA or PCI I/O port virtual addresses and only calls generic `iounmap()` for normal MMIO mappings.

## Dependencies
Depends on generic PCI structures, I/O mapping helpers, and `struct pci_controller` from `asm/pci-bridge.h`.

## Integration Points
Used by generic PCI code when determining whether a mapped address represents an I/O port window or a regular MMIO mapping.

## Risks
The hose list must be kept accurate; stale or missing hose registration would misclassify addresses and either leak or incorrectly unmap them.

## Test/Build Signals
Runtime signal is correct behavior of `pci_iounmap()` and procfs PCI domain reporting on multi-hose systems.
