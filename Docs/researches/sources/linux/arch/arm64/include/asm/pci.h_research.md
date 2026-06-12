# Research: sources/linux/arch/arm64/include/asm/pci.h

## Purpose
Supplies the small arm64 PCI architecture layer: minimum I/O port base, the policy for reassigning bus numbers, and write-combining mmap capability before deferring to the generic PCI implementation.

## Important APIs/Data Structures
Important interfaces are `PCIBIOS_MIN_IO`, `pcibios_assign_all_busses()`, and `arch_can_pci_mmap_wc()`.

## Control Flow
The header’s logic is limited to one policy decision: if the global PCI flag `PCI_REASSIGN_ALL_BUS` is set, arm64 reports that all bus numbers should be reassigned. It also unconditionally declares write-combining PCI mmap support.

## Dependencies
Depends on generic PCI, DMA mapping, slab/types includes, and `asm/io.h`.

## Integration Points
Used by the generic PCI core during bus enumeration and mmap capability checks on arm64 platforms.

## Risks
Policy mistakes here affect global PCI enumeration behavior and userspace BAR mapping properties. Even tiny macro changes can have broad platform consequences.

## Test/Build Signals
Signals are successful PCI enumeration and BAR mmap behavior on arm64 systems, especially with bus renumbering flags enabled.
