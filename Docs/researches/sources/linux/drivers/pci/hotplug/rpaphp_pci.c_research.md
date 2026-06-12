# Research: sources/linux/drivers/pci/hotplug/rpaphp_pci.c

## Purpose
This file provides the PCI and RTAS-specific support routines used by the RPA PCI hotplug core. It reads slot sensor state, handles RTAS busy/error behavior, and initializes a slot's PCI bus/device state.

## Important APIs and Data Structures
The exported functions are `rpaphp_get_sensor_state(struct slot *slot, int *state)` and `rpaphp_enable_slot(struct slot *slot)`. The code uses `struct slot`, `struct pci_controller`, `struct pci_dn`, and EEH PE state. Local constants map RTAS sensor-specific error returns into Linux errnos.

## Control Flow
Sensor reads go through `__rpaphp_get_sensor_state()`, which directly invokes `rtas_call("get-sensor-state")` during EEH recovery to avoid long extended-delay polling, otherwise falling back to `rtas_get_sensor()`. `rpaphp_get_sensor_state()` handles power-required errors by powering the slot on and retrying. `rpaphp_enable_slot()` reads power and presence, finds the slot's PCI bus, records device-list pointers, and if an adapter is present, validates child device nodes, initializes EEH state, and adds PCI devices if the bus is empty.

## Dependencies
It depends on RTAS sensor and power-level services, EEH state inspection, PowerPC PCI bridge data, OF device nodes, generic PCI hotplug device add helpers, and `rpaphp.h`.

## Integration Points
`rpaphp_core.c` calls these helpers when discovering slots and when users enable a registered slot. The direct RTAS path integrates with EEH recovery so hotplug status queries do not stall error handling.

## Risks
Sensor reads can require powering a slot, which changes hardware state during what looks like a query. The EEH optimization assumes the first PHB child PE is the relevant recovery indicator. Enabling requires a valid `pci_bus` and child OF node for present adapters; inconsistent firmware state results in `-EINVAL`.

## Test and Build Signals
Runtime signals include correct adapter status under normal and EEH recovery conditions, successful slot power-on retry when RTAS reports the slot is not unisolated, and configured slot state after `pci_hp_add_devices()` populates the bus.
