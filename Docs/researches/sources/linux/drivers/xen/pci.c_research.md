# Research: sources/linux/drivers/xen/pci.c

## Purpose
This file notifies Xen about PCI devices in dom0, reports MMCONFIG reservations, exposes device reset notification, and tracks optional device-domain ownership metadata.

## Important APIs and Data Structures
`xen_add_device()` and `xen_remove_device()` issue Xen physdev hypercalls for PCI add/remove. `xen_reset_device()` exports FLR reset notification. A bus notifier handles `BUS_NOTIFY_ADD_DEVICE` and `BUS_NOTIFY_DEL_DEVICE`. Under `CONFIG_XEN_DOM0`, `struct xen_device_domain_owner` tracks PCI device ownership by Xen domain with exported register/find/unregister helpers.

## Control Flow
At arch init, dom0 registers a PCI bus notifier. On add, the code reserves MMCONFIG regions once if configured, validates segment width, tries the modern `PHYSDEVOP_pci_device_add`, and falls back to legacy manage-pci hypercalls when needed. It annotates SR-IOV virtual functions, ARI extended functions, and ACPI `_PXM` proximity data when available. Remove mirrors add through modern or legacy hypercalls.

## Dependencies
The file depends on Linux PCI, ACPI, PCI MMCONFIG, SR-IOV, Xen physdev hypercalls, and architecture hypervisor glue.

## Integration Points
PIRQ/MSI setup in the Xen IRQ layer depends on Xen knowing about PCI devices. PCI backend and passthrough paths can use the domain-owner helpers. MMCONFIG reservation reporting coordinates Linux PCI resource discovery with Xen.

## Risks
The modern physdev add path can return `-ENOSYS`, switching the process to legacy behavior and disabling segment-aware support. Devices in segments beyond 16 bits are intentionally not registered because Xen hypercalls cannot encode them. ACPI proximity lookup walks parents and may be absent. Failed add/remove calls warn that passthrough or MSI/MSI-X might fail.

## Test and Build Signals
Build signals include combinations of `CONFIG_PCI_MMCONFIG`, `CONFIG_PCI_IOV`, `CONFIG_ACPI`, and `CONFIG_XEN_DOM0`. Runtime signals include successful bus notifier registration in dom0, no add/remove warnings for PCI devices, MMCONFIG reservation warnings only on real hypercall failures, and correct owner-helper behavior for passthrough users.
