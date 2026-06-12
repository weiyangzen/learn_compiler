# Research: sources/linux/include/linux/pci_hotplug.h

## Purpose
Declares the PCI hotplug core interface used by hotplug controller drivers to register physical slots and expose slot operations to the PCI core and user-facing hotplug controls.

## Important APIs/Data Structures
`struct hotplug_slot_ops` is the controller callback table. It supports slot enable/disable, attention LED control, hardware tests, power/attention/latch/adapter status queries, and an optional `reset_slot` hook that can override generic bus reset behavior.

`struct hotplug_slot` binds the operation table to the core-managed `struct pci_slot`, module owner, and module name. `hotplug_slot_name()` returns the backing PCI slot kobject name. Registration APIs are `__pci_hp_register`, `__pci_hp_initialize`, `pci_hp_add`, `pci_hp_del`, `pci_hp_destroy`, and `pci_hp_deregister`; the public macros `pci_hp_register` and `pci_hp_initialize` inject `THIS_MODULE` and `KBUILD_MODNAME`.

ACPI/native-ownership helpers include `pciehp_is_native`, `acpi_get_hp_hw_control_from_firmware`, `shpchp_is_native`, `acpi_pci_check_ejectable`, `acpi_pci_detect_ejectable`, and `hotplug_is_native`.

## Control Flow
A hotplug controller allocates a `hotplug_slot`, fills `ops`, initializes or registers it against a `pci_bus` slot number and name, and then adds it to the hotplug core. The PCI hotplug core calls the operation callbacks in response to user or kernel slot actions. On teardown, the controller removes, destroys, or deregisters the slot.

Native hotplug routing checks whether a bridge is PCIe hotplug-capable and native-owned or whether SHPC hotplug is native-owned. Without ACPI, native helpers default to true and firmware control acquisition is a no-op success.

## Dependencies
The header depends on PCI core types from `pci.h` (`struct pci_bus`, `struct pci_dev`, `struct pci_slot`) and module macros. When `CONFIG_ACPI` is enabled it includes `linux/acpi.h` and exposes ACPI ejectability checks.

## Integration Points
PCIe hotplug, SHPC hotplug, ACPI slot handling, sysfs slot controls, and PCI bus rescanning/removal paths use this interface. `struct pci_slot` in `pci.h` links back to `struct hotplug_slot`, making this header the hotplug-specific extension of the generic physical-slot model.

## Risks
Callbacks run on physical slot operations and can affect device power, reset, and removal, so controller drivers must serialize with PCI rescan/remove paths and report accurate presence and latch state. Incorrect native-ownership handling can let the OS drive firmware-owned hotplug hardware. `reset_slot` takes a `probe` flag; implementations must distinguish reset capability probing from an actual reset.

## Test/Build Signals
Build coverage should include `CONFIG_ACPI=y` and `CONFIG_ACPI=n` to verify real declarations and inline fallbacks. Functional tests should register a slot, expose its name, exercise add/delete/deregister paths, validate each status callback, verify slot reset probing, and confirm native hotplug ownership decisions for PCIeHP and SHPC bridges.
