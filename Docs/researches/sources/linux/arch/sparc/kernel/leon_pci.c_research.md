# Research: sources/linux/arch/sparc/kernel/leon_pci.c

## Purpose
This file is a thin common helper for LEON PCI host controllers. It converts a `struct leon_pci_info` description into a Linux PCI host bridge, feeds the generic PCI core the I/O, memory, and bus-number windows, and triggers root-bus scanning.

## Important APIs and Data Structures
- Single exported routine: `leon_pci_init(struct platform_device *ofdev, struct leon_pci_info *info)`.
- Uses `struct leon_pci_info` fields `io_space`, `mem_space`, `busn`, `ops`, and `map_irq`.
- Relies on `struct pci_host_bridge` and the generic PCI resource list API.

## Control Flow
`leon_pci_init()` allocates a host bridge, builds a temporary resource list, and adds I/O space with an offset correcting for the low 4KB hole in LEON PCI I/O mapping. It then attaches memory and bus-number resources, binds host-bridge callbacks (`ops`, `swizzle_irq`, `map_irq`), and calls `pci_scan_root_bus_bridge()`. On success it assigns unassigned resources and enumerates devices on the root bus.

## Dependencies
- Generic PCI host-bridge APIs from `<linux/pci.h>`.
- Device-tree-backed parent device supplied by LEON PCI host drivers.
- `struct leon_pci_info` from `<asm/leon_pci.h>`.

## Integration Points
- Called by both `leon_pci_grpci1.c` and `leon_pci_grpci2.c` after those files finish hardware-specific setup.
- Delegates all config-space accesses and IRQ mapping decisions to the host-specific `pci_ops` and `map_irq` callbacks.

## Risks
- This helper assumes the host-specific driver already reserved and correctly described all windows.
- The hard-coded I/O offset compensation is correct only if the underlying LEON host window really reserves the first 4KB.

## Test/Build Signals
- No initcall or exports beyond the helper function itself; successful integration is signaled by downstream host drivers invoking it during probe.
- Behavior is mostly visible through PCI enumeration and resource assignment on LEON platforms.
