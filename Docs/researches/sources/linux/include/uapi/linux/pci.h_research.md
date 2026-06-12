# Research: sources/linux/include/uapi/linux/pci.h

## Purpose
This header provides generic PCI UAPI helpers and `/proc/bus/pci` ioctl constants, while including the larger PCI register definition header.

## Important APIs/Data Structures
`PCI_DEVFN(slot, func)`, `PCI_SLOT(devfn)`, and `PCI_FUNC(devfn)` pack and unpack the PCI slot/function byte. `PCIIOC_CONTROLLER`, `PCIIOC_MMAP_IS_IO`, `PCIIOC_MMAP_IS_MEM`, and `PCIIOC_WRITE_COMBINE` define legacy `/proc/bus/pci/X/Y` ioctls. `enum pci_hotplug_event` names link up/down and card present/not-present events.

## Control Flow
There is no direct runtime flow in the header. Userspace computes device function numbers with macros and may issue the legacy PCI procfs ioctls to select mmap space or write-combining behavior.

## Dependencies
The header includes `<linux/pci_regs.h>`, making all PCI register offsets and bit masks available through this include.

## Integration Points
It integrates with PCI enumeration tools, legacy procfs PCI accessors, and hotplug event consumers. Modern code may use sysfs or libpci, but these macros remain ABI-visible.

## Risks
`PCI_DEVFN` masks slot to 5 bits and function to 3 bits, matching conventional PCI encoding. The ioctl constants are legacy and specific to `/proc/bus/pci` nodes. Hotplug event values are enum ordinals and should be treated as ABI constants.

## Test/Build Signals
Build tests should confirm helper macro results for boundary slot/function values. Runtime tests for procfs ioctls require systems with `/proc/bus/pci` support and appropriate permissions.
