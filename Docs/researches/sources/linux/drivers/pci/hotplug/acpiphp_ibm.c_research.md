# Research: sources/linux/drivers/pci/hotplug/acpiphp_ibm.c

## Purpose
`acpiphp_ibm.c` is an IBM-specific ACPI PCI hotplug extension. It provides attention LED callbacks, exposes the IBM aPCI table through sysfs, and forwards IBM ACPI hotplug events to user space.

## Important APIs/Data Structures
The file defines `union apci_descriptor` to parse descriptors from the IBM `APCI` ACPI package, including slot ID, bus/device/slot numbers, attention state, status bytes, and `_SUN`. `struct notification` stores the ACPI device and pending event byte for synthesized notifications. A global `ibm_attention_info` registers `ibm_set_attention_status()` and `ibm_get_attention_status()` with the ACPI hotplug core.

## Control Flow
Module init walks the ACPI namespace looking for an enabled IBM pseudo-device with HID `IBM37D0` or `IBM37D4`. It fetches the ACPI device, registers attention callbacks, installs an ACPI notify handler, computes the `APCI` table size, and creates `/sys/bus/pci/slots/apci_table`.

Setting attention status maps the Linux hotplug slot `_SUN` back to an IBM aPCI slot descriptor, then evaluates `APLS(slot_id, status)` on the IBM ACPI handle. Getting attention status reads the APCI table, finds the descriptor for the slot, and derives LED state from descriptor bits. The sysfs binary attribute reads the full flattened APCI table only from offset zero. The notify handler combines IBM subevents and calls `acpi_bus_generate_netlink_event()`.

Exit unregisters the attention provider, removes the notify handler, and removes the sysfs binary file.

## Dependencies
The file depends on ACPI namespace walking/evaluation, ACPI netlink event generation, sysfs binary attributes, the PCI slots kset, ACPI hotplug attention registration, and IBM firmware methods `APCI` and `APLS`.

## Integration Points
It extends `acpiphp_core.c` by registering an attention provider. It exposes firmware data under the PCI slots sysfs hierarchy and emits ACPI bus netlink events that user space can consume.

## Risks
The table parser trusts descriptor lengths from firmware while walking the flattened APCI buffer. Attention mapping depends on slot numbers matching `_SUN`. Init creates the sysfs file after registering attention and notify; failure after notify install does not visibly unwind all earlier setup in the success path. The notification protocol stores partial event state between calls.

## Test/Build Signals
Build signals include `CONFIG_HOTPLUG_PCI_ACPI_IBM` and ACPI hotplug core availability. Runtime signals include discovery of an IBM aPCI ACPI device, successful attention registration, successful `APCI` table read, readable `apci_table` sysfs binary file, functioning `APLS` LED updates, and generated ACPI netlink events on IBM firmware notifications.
