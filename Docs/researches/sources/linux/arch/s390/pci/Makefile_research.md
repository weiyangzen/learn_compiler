# Research: sources/linux/arch/s390/pci/Makefile

## Purpose
Kbuild manifest for the s390 PCI subsystem.

## Important APIs/Data Structures
- Main object list under `obj-$(CONFIG_PCI)` includes `pci.o` plus IRQ, CLP, event, debug, instruction, MMIO, bus, KVM hook, report, and fixup support objects.
- `obj-$(CONFIG_PCI_IOV) += pci_iov.o`
- `obj-$(CONFIG_SYSFS) += pci_sysfs.o`

## Control Flow
When `CONFIG_PCI` is enabled, Kbuild links the core s390 PCI subsystem from a multi-object set centered on `pci.o`. Optional SR-IOV and sysfs pieces are added only when their configuration symbols are enabled.

## Dependencies
- Kbuild plus config symbols `CONFIG_PCI`, `CONFIG_PCI_IOV`, and `CONFIG_SYSFS`.

## Integration Points
- Defines the subsystem composition that the rest of the architecture and driver stack depend on.
- Shows that `pci.c` is only one part of a broader s390 PCI implementation, with CLP, IRQ, bus, MMIO, and reporting split across companion objects.

## Risks
- Build-manifest drift can create unresolved symbols or silently omit required functionality from certain configurations.
- Optional objects reflect feature partitioning; incorrect config combinations can remove behavior that higher layers expect.

## Test/Build Signals
- The Makefile itself is a build-time contract.
- Successful `CONFIG_PCI` builds validate object-list completeness and linkage across the subsystem slices.
