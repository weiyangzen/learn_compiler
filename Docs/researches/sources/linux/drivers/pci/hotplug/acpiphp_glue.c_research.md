# Research: sources/linux/drivers/pci/hotplug/acpiphp_glue.c

## Purpose
`acpiphp_glue.c` connects ACPI namespace hotplug events to PCI enumeration, removal, and hotplug slot registration. It discovers ACPI PCI slots under bridges, tracks bridge/slot/function context, handles ACPI notifications, and performs PCI rescan/remove operations.

## Important APIs/Data Structures
The file uses `struct acpiphp_bridge`, `struct acpiphp_slot`, `struct acpiphp_func`, `struct acpiphp_context`, and `struct acpiphp_root_context` from `acpiphp.h`. It maintains a global `bridge_list` protected by `bridge_mutex`, while ACPI hotplug context lifetime is protected by ACPI's hotplug context lock and bridge krefs.

Externally visible APIs include `acpiphp_check_host_bridge()`, `acpiphp_enumerate_slots()`, `acpiphp_remove_slots()`, `acpiphp_enable_slot()`, `acpiphp_disable_slot()`, and status helpers for power, latch, and adapter state.

## Control Flow
Enumeration starts from a PCI bus, finds its ACPI companion, allocates a bridge object, pins the PCI bus/device, installs root or child ACPI hotplug context, adds the bridge to the global list, and walks one ACPI namespace level. Each child with `_ADR` gets an `acpiphp_context`, function metadata, a physical slot grouping by device number, and optionally a user-visible hotplug slot if it is ejectable or a dock device and not handled by native hotplug.

ACPI notifications enter `acpiphp_hotplug_notify()`, which grabs a bridge reference and calls `hotplug_event()` under `pci_lock_rescan_remove()`. Bus checks rescan the bridge or enable the slot. Device checks rescan the slot and may rescan the parent bridge. Eject requests disable and eject the slot. Enable paths scan ACPI and PCI devices, allocate bridge resources, sanitize devices with unassigned resources, configure PCIe settings, connect ACPI config regions, and add devices. Disable paths remove all PCI functions in the slot and trim ACPI devices.

Cleanup unregisters hotplug slots, clears ACPI callbacks, marks slots/bridges going away, removes the bridge from `bridge_list`, and releases references through kref cleanup.

## Dependencies
The file depends on ACPI hotplug context APIs, ACPI scan and power APIs, PCI rescan/remove locking, PCI resource sizing/assignment, PCIe settings, runtime PM, dock detection, native hotplug detection, and `acpiphp_core.c` slot registration.

## Integration Points
PCI bus enumeration/removal code calls `acpiphp_enumerate_slots()` and `acpiphp_remove_slots()`. ACPI notification dispatch calls the installed context notify callback. User-space hotplug slot operations from `acpiphp_core.c` call `acpiphp_enable_slot()` and `acpiphp_disable_slot()`.

## Risks
This file is lifetime-sensitive: contexts, bridge krefs, PCI bus/device refs, and ACPI callback pointers must be balanced during concurrent notifications and removal. It coexists with native PCIe/SHP hotplug and must avoid duplicate user-visible slots while still scanning non-native bridges. Firmware `_STA`, `_ADR`, `_SUN`, and `_EJ0` behavior directly affects slot discovery and removal. Resource assignment failures trigger device removal during sanitize.

## Test/Build Signals
Build signals include successful linkage in `acpiphp-objs`. Runtime signals include hotplug slots registered for ejectable ACPI children, correct response to ACPI bus/device/eject notifications, PCI devices appearing after enable, devices removed after eject, and no use-after-free or stale notification during bus removal.
