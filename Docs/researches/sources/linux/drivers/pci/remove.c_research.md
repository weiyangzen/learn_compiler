# Research: sources/linux/drivers/pci/remove.c

## Purpose

`remove.c` implements PCI device and bus removal for the PCI core. It separates stopping devices, which unbinds drivers and removes userspace/proc/sysfs exposure, from destroying devices, which tears down PCI core subsystems, removes the device from bus lists, releases resources, and drops references.

The file handles single devices, subordinate bus hierarchies, and root bus removal. It is the core path for hot-remove, rescans that delete devices, and host bridge teardown.

## Important APIs/Data Structures

- `pci_stop_and_remove_bus_device(struct pci_dev *dev)`: exported main entry point for removing a device and all children. Requires `pci_rescan_remove_lock` to be held.
- `pci_stop_and_remove_bus_device_locked(struct pci_dev *dev)`: exported GPL wrapper that acquires and releases the rescan/remove lock.
- `pci_remove_bus(struct pci_bus *bus)`: exported bus removal helper that detaches proc/legacy files, removes the bus from global lists, releases bus-number resources, calls bus/arch hooks, and unregisters the bus device.
- `pci_stop_root_bus(struct pci_bus *bus)`: stops all devices below a root bus and releases the host bridge driver.
- `pci_remove_root_bus(struct pci_bus *bus)`: removes devices below a root bus, releases dynamic domain numbers when configured, removes the bus, clears `host_bridge->bus`, and deletes the host bridge device.
- Private helpers: `pci_free_resources()`, `pci_stop_dev()`, `pci_destroy_dev()`, `pci_stop_bus_device()`, and `pci_remove_bus_device()`.

Key structures are `struct pci_dev`, `struct pci_bus`, `struct pci_host_bridge`, `struct resource`, and list nodes such as `dev->bus_list` and `bus->devices`.

## Control Flow

The normal device-removal path is two-phase. `pci_stop_and_remove_bus_device()` first calls `pci_stop_bus_device()` and then `pci_remove_bus_device()`.

`pci_stop_bus_device()` walks subordinate buses in reverse order with safe reverse iteration. The reverse traversal is deliberate: stopping an SR-IOV PF can remove associated VFs and mutate the bus device list, so children and VFs are stopped before the PF. Each device reaches `pci_stop_dev()`, which disables PME activity, checks and clears the "added" state, releases the bound driver, detaches proc entries, removes sysfs files, and removes the OF node.

`pci_remove_bus_device()` then walks subordinate buses forward in depth-first order, recursively removes children, removes the now-empty subordinate bus, clears `dev->subordinate`, and calls `pci_destroy_dev()`. `pci_destroy_dev()` is guarded by the "removed" state bit, tears down DOE sysfs, NPEM, TSM, DOE, IDE, ASPM link state, bridge D3 accounting, releases resources, deletes the device from the bus list under `pci_bus_sem`, calls `device_del()`, and drops the device reference with `put_device()`.

Root bus paths mirror this separation. `pci_stop_root_bus()` stops children and releases the host bridge driver; `pci_remove_root_bus()` removes children, releases a dynamically allocated domain number when applicable, removes the root bus, clears the host bridge bus pointer, and deletes the host bridge device.

## Dependencies

The file depends on PCI core state helpers from `"pci.h"` and public PCI/device APIs from `<linux/pci.h>`, module/device model APIs, OF helpers, platform-device headers, `pci_bus_sem`, and the global rescan/remove lock. It calls into PCI subsystems for PME, procfs, sysfs, OF node management, DOE, NPEM, TSM, IDE, ASPM, bridge D3, bus-number resources, legacy files, architecture bus removal, and host bridge domain number management.

`CONFIG_PCI_DOMAINS_GENERIC` conditionally controls dynamic domain-number release in root bus removal.

## Integration Points

This file integrates with the Linux device model through `device_release_driver()`, `device_del()`, `device_unregister()`, and host bridge device deletion. It integrates with userspace visibility through procfs, sysfs, legacy files, OF nodes, and hotplug-style device removal events. It also coordinates with PCI resource management and global bus lists via `release_resource()`, `pci_bus_release_busn_res()`, `list_del()`, and `pci_bus_sem`.

Removal order is an integration contract for SR-IOV, bridge hierarchies, and child buses: stop children first, remove subordinate buses before destroying parent devices, and hold `pci_rescan_remove_lock` for the public unlocked entry.

## Risks

Ordering bugs can produce use-after-free, stale sysfs/proc entries, driver callbacks after resource release, or list corruption. SR-IOV PF/VF interactions are especially sensitive because removing a PF mutates VF lists. Missing `pci_rescan_remove_lock` around `pci_stop_and_remove_bus_device()` can race with rescans or other remove paths.

Resource release must happen after device-model deletion and PCI subsystem teardown, while list removal must be protected by `pci_bus_sem`. Root-bus removal additionally risks leaking or double-releasing domain numbers and host bridge state if called for non-root buses or out of order.

## Test/Build Signals

Build signals are clean PCI builds with OF and generic domain-number configurations. Runtime validation should exercise hot-remove of endpoints, bridges with subordinate buses, SR-IOV PFs with VFs, and root bus teardown.

Expected signals include driver unbind callbacks before resource release, disappearance of sysfs/proc entries, no stale devices in bus lists, released BAR and bus-number resources, host bridge `bus` cleared after root removal, and no lockdep warning because `pci_stop_and_remove_bus_device()` is called with `pci_rescan_remove_lock` held.
