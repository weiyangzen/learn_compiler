# Research: sources/linux/drivers/pci/hotplug/acpiphp_ampere_altra.c

## Purpose
`acpiphp_ampere_altra.c` is an ACPI PCI hotplug extension for Ampere Altra systems. It provides platform-specific attention LED control by sending ARM SMCCC calls to system firmware.

## Important APIs/Data Structures
The driver registers a platform driver matching ACPI HID `AMPC0008`. It defines `struct acpiphp_attention_info ampere_altra_attn` with `set_attn`, `get_attn`, and module owner fields. The platform firmware UUID is read into `led_service_id[4]`.

## Control Flow
Probe reads the `uuid` fwnode property from the matched platform device and registers the attention callback with `acpiphp_register_attention()`. Remove unregisters that callback. `set_attention_status()` locates the root port for the hotplug slot, disables local IRQs, opens a firmware handle with SMCCC, sends a LED request containing command, LED mode, attention selector, root-port slot/domain information, closes the handle, restores IRQs, and returns an error if firmware reported failure. `get_attention_status()` is unsupported and returns `-EINVAL`.

## Dependencies
The file depends on ACPI platform device matching, PCI hotplug slot data, PCIe root-port lookup, ARM SMCCC support, fwnode property reading, and the ACPI hotplug attention callback API.

## Integration Points
It integrates with the generic ACPI hotplug core only through `acpiphp_register_attention()` and `acpiphp_unregister_attention()`. User-space attention LED writes through the generic hotplug slot interface are routed to this driver when it is registered.

## Risks
Only setting LED status is implemented; reads fail. The driver assumes firmware accepts the SMCCC command IDs and the UUID property. Local IRQs are disabled around firmware calls, so long firmware latency would be harmful. Only one ACPI hotplug attention provider can be registered, so this extension may conflict with another platform extension.

## Test/Build Signals
Build signals include `CONFIG_HOTPLUG_PCI_ACPI_AMPERE_ALTRA`, ACPI hotplug core availability, and ARM SMCCC discovery support. Runtime signals include successful probe of `AMPC0008`, successful UUID read, attention registration success, and visible LED state changes when hotplug attention status is set.
