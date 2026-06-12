# Research: sources/linux/drivers/pci/hotplug/octep_hp.c

## Purpose

This file implements the Marvell OCTEON PCI hotplug controller driver. It binds to a Cavium/Marvell hotplug controller function, registers other functions on the same bus as hotplug slots, removes them from the bus until enabled, and processes MSI-X hotplug enable/disable commands delivered as slot bitmasks.

## Important APIs/Data Structures

- `struct octep_hp_controller` owns the mapped MMIO base, PCI controller device, MSI-X interrupt metadata, work item, registered slot list, and pending command list.
- `struct octep_hp_slot` wraps `struct hotplug_slot` and tracks the associated PCI device pointer, devfn, slot number, and controller.
- `struct octep_hp_cmd` records a queued interrupt command type and slot bitmask.
- `octep_hp_register_slot()` registers a hotplug slot with `pci_hp_register()` and then disables the corresponding PCI function.
- `octep_hp_enable_pdev()` and `octep_hp_disable_pdev()` scan/add or stop/remove the PCI function represented by a slot.
- `octep_hp_intr_handler()` reads and clears MMIO interrupt registers, queues commands, and schedules process-context work.

## Control Flow

- Probe allocates a controller with devres, enables the PCI device, maps BAR 0, sets bus mastering, initializes lists and locks, allocates MSI-X vectors, and requests hotplug enable/disable IRQs.
- Probe then walks devices on the controller's bus. The controller function is skipped; each remaining function is registered as an `octep_hp_<N>` hotplug slot and immediately removed from the bus.
- Hardware interrupt handling determines whether the IRQ is an enable or disable command, reads the corresponding MMIO bitmask, writes it back to clear, allocates a command with `GFP_ATOMIC`, queues it under a spinlock, and schedules work.
- The work handler drains all queued commands. For each command, it walks registered slots and enables or disables each slot whose bit is set in the command mask.
- Devres cleanup frees IRQ vectors, flushes work, deregisters hotplug slots, re-enables devices before teardown, and frees slot objects.

## Dependencies

- Uses the generic PCI hotplug API through `pci_hp_register()` and `pci_hp_deregister()`.
- Uses PCI core enumeration and removal APIs: `pci_scan_single_device()`, `pci_bus_assign_resources()`, `pci_bus_add_device()`, and `pci_stop_and_remove_bus_device_locked()`.
- Uses MSI-X APIs `pci_alloc_irq_vectors()`, `pci_irq_vector()`, `devm_request_irq()`, and `pci_free_irq_vectors()`.
- Uses MMIO `readq()`/`writeq()`, workqueues, spinlocks, mutexes, devres cleanup actions, and guarded mutex cleanup syntax.

## Integration Points

- User space can enable or disable slots through the hotplug core's `power` sysfs attribute, which calls `octep_hp_enable_slot()` or `octep_hp_disable_slot()`.
- Firmware/hardware can enable or disable slots asynchronously through the controller's MSI-X command registers.
- Slot numbers are mapped to bits in the interrupt value, so the probe-time bus walk order defines the command mask contract.
- The driver assumes the hotplug controller is function 0 and hotplug-managed devices are the remaining functions on the same PCI bus.

## Risks

- `octep_hp_enable_pdev()` calls `pci_bus_add_device()` after `pci_scan_single_device()` without checking whether scanning returned `NULL`.
- Slot numbering is positional and bounded only by the 64-bit interrupt mask; buses with more functions than expected could exceed the mask model.
- Disabling devices during probe is visible to the rest of the PCI subsystem, so ordering with other drivers matters.
- IRQ cleanup flushes work after freeing vectors, but queued commands are freed only by the worker; cleanup ordering relies on `flush_work()` draining all pending command nodes.
- The driver uses shared IRQ flags even though MSI-X interrupts are normally not shared; this is harmless in many cases but affects handler assumptions.

## Test/Build Signals

- Build signal: requires modern kernel helpers such as `guard(mutex)`, devres cleanup actions, and 64-bit MMIO accessors.
- Probe signal: matching device ID `PCI_VENDOR_ID_CAVIUM:0xa0e3` should register `octep_hp_<N>` slots for non-controller functions on the bus.
- Runtime signal: enable/disable interrupts should log received commands and add/remove the associated PCI functions.
- Sysfs signal: writing hotplug power state should invoke the same enable/disable paths as hardware commands.
