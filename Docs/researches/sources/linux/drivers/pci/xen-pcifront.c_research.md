# Research: sources/linux/drivers/pci/xen-pcifront.c

## Purpose
This file implements the Xen PCI passthrough frontend. In a Xen PV guest, it registers a XenBus frontend named `pcifront`, publishes a grant-shared operation page and event channel to the backend, creates guest PCI root buses, and forwards PCI config, MSI/MSI-X, hot reconfiguration, and AER recovery operations to the backend.

## Important APIs/data structures
- `struct pcifront_device` owns the `xenbus_device`, root bus list, event channel, IRQ, grant reference, shared info page, AER work item, and operation flags.
- `struct pcifront_sd` embeds `struct pci_sysdata` and links each scanned PCI root bus back to the frontend.
- `pcifront_bus_ops` implements PCI config-space `.read` and `.write` through Xen `xen_pci_op`.
- `pci_frontend_ops` supplies Xen MSI/MSI-X enable/disable callbacks when `CONFIG_PCI_MSI` is enabled.
- `struct xenbus_driver xenpci_driver` wires probe, remove, and backend-state callbacks.

## Control flow
Module init rejects non-PV domains, the initial domain, and systems without PV devices, then registers MSI frontend hooks and the XenBus frontend. Probe allocates `pcifront_device`, sets up the shared ring page, marks AER-handler support, initializes work and locks, allocates/binds an event channel, publishes XenStore keys, and switches to `Initialised`. When the backend reaches `Connected`, `pcifront_try_connect()` installs the singleton frontend and scans roots listed in XenStore, defaulting to `0000:00` when no root list exists. Bus scanning creates or rescans PCI root buses with `pci_scan_root_bus()`, explicitly scans all devfn values, claims backend-assigned resources, and adds devices. Backend `Reconfiguring` removes devices marked `Closing`; `Reconfigured` rescans. Closing states free roots and disconnect.

## Dependencies
The file depends on XenBus, event channels, grant tables, Xen PCI interface structs, Xen IRQ polling, the Linux PCI core, MSI descriptors, workqueues, spinlocks, and Xen SWIOTLB/platform headers.

## Integration points
It plugs into PCI config access through `pci_ops`, into Xen MSI routing through the global `xen_pci_frontend`, into the PCI error recovery callbacks for AER, and into XenBus state transitions for hotplug and teardown. PCI resources are intentionally claimed as supplied by the backend rather than reassigned locally.

## Risks
`do_pci_op()` serializes all shared-page operations and has a two-second response timeout; backend stalls become failed config accesses. The frontend is effectively singleton via `pcifront_dev`. AER uses the same event channel as config operations, so missed backend requests are mitigated by rescheduling checks. Root bus teardown directly removes all devices and frees bus sysdata, so state transitions must remain ordered. Nonzero PCI domains require `CONFIG_PCI_DOMAINS`.

## Test/build signals
Build signals include `CONFIG_XEN`, `CONFIG_PCI`, and optional `CONFIG_PCI_MSI`. Runtime signals include XenStore transition success, visible `pcifront` module alias `xen:pci`, detected PCI devices under frontend roots, successful config reads/writes, MSI vector assignment, AER callback dispatch, and clean device removal during XenBus reconfiguration.
