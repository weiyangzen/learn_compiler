# Research: sources/linux/drivers/pci/endpoint/pci-ep-cfs.c

## Purpose
`pci-ep-cfs.c` provides the configfs frontend for the PCI endpoint subsystem. It creates the `/config/pci_ep` hierarchy, exposes endpoint controllers and endpoint function types, lets users create EPF instances, configure PCI header and interrupt counts, link EPFs to EPCs, and associate virtual functions with physical functions.

## Important APIs/Data Structures
`struct pci_epf_group` wraps a configfs group, primary/secondary EPC subgroups, the `struct pci_epf`, and an IDR index. `struct pci_epc_group` wraps a controller configfs group, the referenced `struct pci_epc`, and the current `start` state. Static globals include `functions_idr`, `functions_mutex`, `functions_group`, and `controllers_group`.

Exported APIs are `pci_ep_cfs_add_epc_group()`, `pci_ep_cfs_remove_epc_group()`, `pci_ep_cfs_add_epf_group()`, and `pci_ep_cfs_remove_epf_group()`. These are used by endpoint controller creation and EPF driver registration.

## Control Flow
Module init registers the `pci_ep` configfs subsystem and creates default `functions` and `controllers` groups. EPC creation calls `pci_ep_cfs_add_epc_group()`, which registers a controller group, obtains the EPC by name with `pci_epc_get()`, and exposes a writable `start` attribute. Writing `start=1` calls `pci_epc_start()`, while writing false calls `pci_epc_stop()`.

EPF driver registration creates function-type groups under `functions`. Creating an item under a function type allocates a `pci_epf_group`, assigns an IDR index, creates a named `pci_epf`, initializes standard PCI header attributes, adds `primary` and `secondary` link subgroups, and lets the EPF driver add type-specific configfs attributes. Linking an EPF to an EPC calls `pci_epc_add_epf()`, then `pci_epf_bind()`, then `pci_epc_notify_pending_init()`. Unlinking warns if the EPC is started, unbinds the EPF, and removes it from the EPC.

## Dependencies
This file depends on configfs, IDR allocation, endpoint function APIs, endpoint controller APIs, and module support. It uses `kstrto*()` parsers and `sysfs_emit()` for attribute operations.

## Integration Points
It is the user-facing orchestration layer for endpoint setup. `pci-epc-core.c` registers controller groups here, while `pci-epf-core.c` registers function type groups here. Endpoint function drivers provide optional `add_cfs()` callbacks for per-function attributes. User-space scripts create EPF instances and symlinks to bind EPFs to primary or secondary EPCs.

## Risks
Configfs link/unlink operations can race with user attempts to start/stop controllers; the code warns but does not forcibly stop a started EPC before unlink. Header fields are writable directly, so invalid endpoint identities can be configured by user space. Failed creation paths must unwind IDR entries, allocated names, devices, and groups. Virtual EPF links require the EPF core to enforce that VFs are not already bound.

## Test/Build Signals
Build signals are successful configfs and endpoint symbol resolution under `CONFIG_PCI_ENDPOINT_CONFIGFS`. Runtime signals include `/config/pci_ep/functions` and `/config/pci_ep/controllers` creation, successful EPF instance creation, readable/writable header attributes, successful symlink bind/unbind, and `start` toggling that calls into the EPC.
