# Research: sources/linux/drivers/pci/hotplug/pci_hotplug_core.c

## Purpose

This file is the generic PCI hotplug core. It initializes hotplug slot objects, publishes optional sysfs attributes based on driver-provided operations, sends add uevents, deregisters slots, and provides helpers for suppressing hotplug reactions to known spurious link changes.

## Important APIs/Data Structures

- `__pci_hp_register()` combines initialization and sysfs publication for a `struct hotplug_slot`.
- `__pci_hp_initialize()` creates or references a `struct pci_slot`, attaches the hotplug slot, and records module ownership metadata.
- `pci_hp_add()`, `pci_hp_del()`, `pci_hp_destroy()`, and `pci_hp_deregister()` split publication, unpublication, and object destruction.
- Sysfs attributes include `power`, `attention`, `latch`, `adapter`, and `test`; each is created only when the driver's `hotplug_slot_ops` supports the needed callback.
- Link-change suppression APIs include `pci_hp_ignore_link_change()`, `pci_hp_unignore_link_change()`, and `pci_hp_spurious_link_change()`.

## Control Flow

- A hotplug driver calls `pci_hp_register()` or the split initialize/add sequence. Initialization validates the slot and ops, calls `pci_create_slot()`, stores cross-pointers, and makes the slot usable inside the kernel.
- Publication calls `fs_add_slot()`, which creates a module symlink and optional sysfs files according to callback availability. It then sends a `KOBJ_ADD` uevent.
- Sysfs reads dispatch to callback wrappers such as `get_power_status()` and emit decimal values. Writes parse numeric input and invoke enable/disable, attention, or hardware-test callbacks.
- Deregistration removes sysfs files and module symlink, detaches the hotplug slot from the `pci_slot`, and destroys the slot reference.
- Spurious link-change helpers mark a bridge's private flags while a known disruptive operation is in progress, wake waiters when done, and let hotplug drivers detect and clear the condition.
- Device initialization also calls `cpci_hotplug_init(debug)` through `device_initcall()`.

## Dependencies

- Uses kernel kobjects, sysfs, module ksets, wait queues, bit operations, and PCI slot APIs.
- Depends on public hotplug interfaces from `<linux/pci_hotplug.h>`.
- Includes internal PCI declarations from `../pci.h` and CompactPCI initialization from `cpci_hotplug.h`.
- Exports most registration and lifecycle APIs with `EXPORT_SYMBOL_GPL()` for hotplug controller drivers.

## Integration Points

- IBM, PCIeHP, OCTEON, and other hotplug drivers register their slots here to expose a common sysfs ABI.
- User space controls slots through the generated sysfs attributes; the core translates those writes into driver-specific `hotplug_slot_ops`.
- PCI core and endpoint drivers can bracket operations that intentionally disturb a downstream link with the ignore/unignore link-change helpers.
- `pci_slot` objects are shared with other PCI slot providers, so this core cooperates with existing slot registration by refcounting through `pci_create_slot()`.

## Risks

- Sysfs attribute visibility depends entirely on callback presence; drivers with incomplete ops expose a narrower ABI.
- `simple_strtoul()` parsing accepts loose input and masks to the target integer width, so invalid-looking strings may not fail as strictly as newer parsers.
- `pci_hp_destroy()` assumes a valid `slot->pci_slot`; callers must pair lifecycle functions correctly.
- Link-change suppression is advisory: drivers still need to re-read link/presence state because a genuine event can occur during the suppression window.
- Error unwinding in `fs_add_slot()` must remove only files that were created, which is why the `has_*_file()` predicates are repeated on each unwind label.

## Test/Build Signals

- Build signal: exported symbols must satisfy all hotplug controller users.
- Sysfs signal: a registered slot should have only the attributes corresponding to its `hotplug_slot_ops` callbacks, plus a `module` symlink when the module kobject is found.
- Uevent signal: `pci_hp_add()` should emit `KOBJ_ADD` for newly published slots.
- Link-change signal: callers of `pci_hp_spurious_link_change()` block while `PCI_LINK_CHANGING` is set and then observe/clear `PCI_LINK_CHANGED`.
