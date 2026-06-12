# Research: sources/linux/arch/xtensa/kernel/pci.c

## Purpose
- Provides Xtensa-specific PCI BIOS helpers for resource alignment, subordinate-bus fixups, and `/proc/bus/pci` I/O-bar mmap support.

## Important APIs/Data Structures
- `pcibios_align_resource()`, `pcibios_fixup_bus()`, and `pci_iobar_pfn()`.

## Control Flow
- `pcibios_align_resource()` preserves the special low-10-bit alias-avoidance policy for I/O port space and delegates memory resource alignment to `pci_align_resource()`.
- `pcibios_fixup_bus()` only does subordinate-bridge base refresh when a bus has a parent.
- `pci_iobar_pfn()` translates a device BAR's I/O address into the controller-relative PFN used by mmap.

## Dependencies
- Depends on generic PCI core types and Xtensa's `pci-bridge.h` controller descriptor.

## Integration Points
- Used during PCI enumeration and by userspace interfaces that mmap PCI I/O space through procfs.

## Risks
- Resource-alignment policy is architecture and hardware sensitive; wrong alignment can collide with legacy devices or expose the wrong BAR offsets to userspace.

## Test/Build Signals
- Build signal is successful PCI-only compilation.
- Runtime signals are stable PCI resource allocation and correct procfs BAR mappings.
