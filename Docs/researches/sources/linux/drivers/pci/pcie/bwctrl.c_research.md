# Research: sources/linux/drivers/pci/pcie/bwctrl.c

## Purpose

`bwctrl.c` implements the PCIe bandwidth controller port service. It updates cached link speed when bandwidth notification interrupts occur and provides a helper to request downstream link speed changes while respecting supported speeds of both link partners.

## Important APIs/Data Structures

`struct pcie_bwctrl_data` stores a mutex serializing link speed changes and an optional thermal cooling device. `pcie_set_target_speed()` is the main exported helper for changing a port's target link speed. `pcie_reset_lbms()` clears the cached Link Bandwidth Management Status seen flag and clears the hardware LBMS bit.

The service driver is `pcie_bwctrl_driver`, registered for `PCIE_PORT_SERVICE_BWCTRL`.

## Control Flow

`pcie_set_target_speed()` validates the requested PCIe speed, returns early when the subordinate bus is already at that speed, selects the best target speed supported by the port and first downstream device, then takes a global read semaphore and per-port mutex before programming Link Control 2 Target Link Speed and retraining the link. It returns `-EAGAIN` if retraining succeeds but the requested speed is not achieved on a non-empty bus.

Service probe rejects ports marked `no_bw_notif` or missing a subordinate bus, allocates service data, initializes the mutex, installs the IRQ while holding the global write semaphore, enables notifications, and registers a cooling device opportunistically. The IRQ handler reads Link Status, filters LBMS/LABS events, records LBMS observation, clears event bits, and calls `pcie_update_link_speed()` after clearing to avoid missing a change. Suspend disables notifications; resume reenables them; remove unregisters cooling, disables notifications, frees IRQ, and clears `port->link_bwctrl`.

## Dependencies

The file depends on PCIe capability accessors, link retraining, bus speed caches, `pci_bus_sem`, thermal cooling registration, IRQ handling, and the PCIe port service bus. It uses `pcie_update_link_speed()` and speed conversion definitions from the PCI core private header.

## Integration Points

`portdrv.c` exposes bandwidth control as a port service when Link Bandwidth Notification Capability is present and multiple speeds are supported. The service shares the PCIe capability interrupt vector with PME/hotplug-style notifications. Thermal code can use the registered cooling device to request speed throttling through `pcie_set_target_speed()`.

## Risks

Speed changes race with port removal unless guarded by `pcie_bwctrl_setspeed_rwsem`. Empty buses may not train to higher speeds, so the code avoids treating that as a hard failure. Only the first downstream device is considered when intersecting speeds, which matches the immediate link partner model but matters for switch topologies. Incorrect event clear/read ordering could miss LBMS/LABS transitions.

## Test/Build Signals

Build signals include `CONFIG_PCIEPORTBUS`, because this object is built with the port bus. Runtime signals include service probe logs, IRQ handling on link bandwidth changes, updated subordinate `cur_bus_speed`, `PCI_LINK_LBMS_SEEN` flag behavior, successful link retraining through `pcie_set_target_speed()`, and clean removal while speed changes are blocked.
