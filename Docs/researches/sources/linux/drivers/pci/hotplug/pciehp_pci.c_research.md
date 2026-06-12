# Research: sources/linux/drivers/pci/hotplug/pciehp_pci.c

## Purpose
This file implements PCI bus enumeration and removal for devices below a PCIe hotplug bridge. It is the bus-management companion to the hardware controller code in `pciehp_hpc.c`.

## Important APIs and Data Structures
The exported functions are `pciehp_configure_device(struct controller *ctrl)` and `pciehp_unconfigure_device(struct controller *ctrl, bool presence)`. They operate on `struct controller`, its port device `ctrl->pcie->port`, the subordinate bus, and the device at `PCI_DEVFN(0, 0)`, reflecting the PCIe hotplug one-device-per-slot model.

## Control Flow
`pciehp_configure_device()` takes the global PCI rescan/remove lock, rejects already-enumerated devices with `-EEXIST`, scans function zero of the subordinate bus, adds any discovered downstream bridges, assigns unassigned bridge resources, configures PCIe bus settings, temporarily releases `reset_lock` while binding drivers, and then caches the device serial number. `pciehp_unconfigure_device()` optionally marks the whole subtree disconnected for surprise removal, locks rescan/remove, iterates the subordinate device list in reverse so VFs are removed before PFs, temporarily releases `reset_lock` around driver unbind, removes each device, and for safe removal disables bus mastering, SERR, and INTx generation.

## Dependencies
It depends on generic PCI scan/remove/resource APIs, `pciehp.h`, `../pci.h`, and the pciehp reset lock protocol established by controller code. It also depends on the SR-IOV removal ordering assumption documented in the reverse traversal.

## Integration Points
Higher-level pciehp state-machine code calls these helpers when the hardware layer reports that a slot should be enabled or disabled. The functions integrate with bridge resource assignment, child bridge hotplug registration, PCI driver binding, and serial-number replacement checks in `pciehp_hpc.c`.

## Risks
Deadlock avoidance depends on releasing and reacquiring `reset_lock` around driver core operations. Surprise removal must avoid config-space accesses to gone devices by marking them disconnected early. Enumeration assumes function zero exists under the hotplug bridge, so unusual multifunction or broken endpoints may fail to appear.

## Test and Build Signals
Build coverage follows the PCIe hotplug driver. Useful runtime signals are successful hot-add enumeration, no `No new device found` errors for valid inserts, correct hot-remove driver unbind ordering, and SR-IOV PF/VF removal without iterator corruption.
