# Research: sources/linux/drivers/pci/hotplug/ibmphp_core.c

## Purpose

This file is the IBM PCI hotplug driver's core module and hotplug-operation implementation. It initializes EBDA-derived platform state, resource management, PCI registration, and HPC polling; exposes PCI hotplug slot operations; powers slots on/off; validates slot state; configures and unconfigures PCI devices; and tears the driver down.

## Important APIs/Data Structures

- Module globals include `ibmphp_debug`, `ibmphp_pci_bus`, `max_slots`, `irqs[16]`, and `init_flag`.
- `ibmphp_hotplug_slot_ops` exposes attention, enable, disable, power, attention, latch, and adapter-status operations.
- Public core helpers are `ibmphp_init_devno()`, `ibmphp_update_slot_info()`, and `ibmphp_do_disable_slot()`.
- Slot state refresh flows through `slot_update()`, `get_cur_bus_info()`, and `ibmphp_hpc_readslot()`.
- Power and bus control use `ibmphp_hpc_writeslot()` commands such as `HPC_SLOT_ON`, `HPC_SLOT_OFF`, and `HPC_BUS_*`.
- Device lifecycle helpers are `ibm_configure_device()`, `ibm_unconfigure_device()`, and `bus_structure_fixup()`.

## Control Flow

Module init copies root bus 0 into `ibmphp_pci_bus`, sets debug state, initializes IRQ bookkeeping, reads EBDA data, initializes resources, computes maximum slot number, registers PCI hotplug slots, initializes slot/controller options, powers off empty powered slots, dumps debug resource state, and starts the HPC polling thread.

Hotplug enable locks operations, validates that a present closed-latch slot is not powered good, blinks attention, optionally sets the bus speed/mode if the bus is empty and controllable, checks bus electrical limitations, powers on the slot, refreshes status, allocates a `pci_func`, calls `ibmphp_configure_card()` to assign resources, scans/adds PCI devices, turns attention off, and updates PCI bus speed metadata.

Hotplug disable locks operations and calls `ibmphp_do_disable_slot()`. Disable validates powered present closed-latch state when appropriate, blinks attention, creates a `pci_func` for boot-time devices if needed, removes PCI devices from the kernel, unconfigures resources unless handling a forced fault/latch path, writes `HPC_SLOT_OFF`, refreshes status, and updates hotplug state.

Module exit stops the HPC polling thread and calls `ibmphp_unload()`, which deregisters/free slots, releases resources, frees EBDA/HPC queues, and frees the copied PCI bus.

## Dependencies

- IBM private contract from `ibmphp.h`.
- Other IBM hotplug files for EBDA access, resource allocation, PCI card configuration, HPC reads/writes, operation locking, and polling.
- Linux PCI core scanning/removal APIs, PCI hotplug core, x86 IRQ routing, and IO-APIC IRQ lookup.
- ServerWorks CIOBX device detection for one bus-speed workaround in `set_bus()`.

## Integration Points

- PCI hotplug core calls `ibmphp_hotplug_slot_ops` for user-visible slot operations.
- EBDA initialization supplies the slot/controller/resource topology consumed here.
- HPC access layer performs hardware command/status transactions and operation locking.
- Resource layer provides `ibmphp_configure_card()` and `ibmphp_unconfigure_card()` for assigning and freeing PCI resources.
- PCI core integration happens through `pci_scan_slot()`, `pci_bus_add_devices()`, `pci_hp_add_bridge()`, and `pci_stop_and_remove_bus_device()`.

## Risks

- The file depends on EBDA, resource, and HPC subsystems being initialized in a strict order; error paths call broad unload cleanup that must tolerate partial initialization.
- `bus_structure_fixup()` manually allocates temporary bus/device objects and scans missing primary buses, which is fragile around PCI core expectations.
- Status callbacks copy slot state locally but depend on fresh HPC reads; stale or failed reads can leave output values undefined.
- Bus speed/mode selection has platform-specific logic and a CIOBX workaround, so unsupported adapters or firmware bugs can cause rejected enables.
- Forced disable paths for latch/power faults intentionally skip full resource reclamation and only remove kernel PCI devices.
- `ibm_unconfigure_device()` calls `pci_dev_put(func->dev)` after removing functions, so reference ownership must stay correct.

## Test/Build Signals

- Build signal: links against IBM EBDA, resource, PCI, and HPC helper files with the ops symbol exported through `ibmphp.h`.
- Init signal: logs should show driver version, successful EBDA/resource initialization, PCI registration, slot ops initialization, and polling thread startup.
- Enable signal: a successful add should set bus info, power the slot, configure resources, scan/add PCI devices, and turn attention off.
- Disable signal: a successful remove should remove PCI devices, unconfigure resources, power the slot off, and update bus speed metadata.
- Status signal: hotplug-core power, attention, latch, and adapter-present reads should match raw HPC status after `READ_SLOTSTATUS` and `READ_EXTSLOTSTATUS`.
