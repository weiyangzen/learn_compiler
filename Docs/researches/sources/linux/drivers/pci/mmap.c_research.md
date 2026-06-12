# Research: sources/linux/drivers/pci/mmap.c

## Purpose
This file provides generic helpers for mmap of PCI resources through sysfs/procfs or architecture-generic PCI mmap support.

## Important APIs and Data Structures
The primary APIs are `pci_mmap_resource_range()` under `ARCH_GENERIC_PCI_MMAP_RESOURCE` and `pci_mmap_fits()` under sysfs/procfs mmap configurations. The file defines `pci_phys_vm_ops` with optional physical access support.

## Control Flow
`pci_mmap_resource_range()` verifies the requested VMA pages fit within the BAR, sets device or write-combining page protection, translates I/O BAR mappings through `pci_iobar_pfn()` or memory BARs by adding the resource PFN, attaches VM ops, and calls `io_remap_pfn_range()`. `pci_mmap_fits()` checks whether a VMA offset and length fit inside the selected PCI resource, translating procfs offsets through `pci_resource_to_user()` when needed.

## Dependencies
The file depends on Linux MM APIs, PCI resource helpers, architecture mmap configuration macros, and `pci.h` internal helpers.

## Integration Points
PCI sysfs and procfs resource mmap paths use these helpers to validate and establish userspace mappings of device resources. Architecture code can opt into the generic implementation.

## Risks
Bounds checks are page-based and depend on accurate BAR lengths. I/O resource mmap depends on architecture-specific `pci_iobar_pfn()` behavior. Write-combining changes cache attributes, so callers must request it only for resources where that is safe.

## Test and Build Signals
Runtime tests include valid and overlarge mmap attempts for memory and I/O BARs, write-combining mappings, procfs offset compatibility, and expected `-EINVAL` for out-of-range VMAs.
