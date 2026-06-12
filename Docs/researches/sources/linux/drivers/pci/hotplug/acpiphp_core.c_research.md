# Research: sources/linux/drivers/pci/hotplug/acpiphp_core.c

## Purpose
`acpiphp_core.c` provides the generic PCI hotplug slot interface for ACPI PCI hotplug. It registers user-visible hotplug slots, implements `hotplug_slot_ops`, and brokers optional platform-specific attention LED callbacks.

## Important APIs/Data Structures
The file defines `acpi_hotplug_slot_ops` with enable, disable, set/get attention, get power, get latch, and get adapter callbacks. It owns the global `acpiphp_disabled` module parameter and a single `struct acpiphp_attention_info *attention_info`.

Exported APIs are `acpiphp_register_attention()`, `acpiphp_unregister_attention()`, `acpiphp_register_hotplug_slot()`, `acpiphp_unregister_hotplug_slot()`, and `acpiphp_init()`.

## Control Flow
Extension drivers may register an attention provider if no provider is already present and both callbacks are supplied. Generic hotplug slot callbacks convert `struct hotplug_slot` back to the ACPI slot wrapper and delegate enable/disable/status operations to `acpiphp_glue.c`. Attention set/get operations temporarily take a module reference on the registered provider before invoking its callback.

Slot registration allocates `struct slot`, assigns ACPI slot linkage and `_SUN`, names the slot from `_SUN`, and registers it with `pci_hp_register()`. Unregistration deregisters the hotplug slot and frees the wrapper. `acpiphp_init()` logs driver version and whether the module was disabled by parameter.

## Dependencies
The file depends on PCI hotplug core APIs, PCI ACPI helpers, module parameters, the shared ACPI hotplug header, and the enable/disable/status implementations in `acpiphp_glue.c`.

## Integration Points
`acpiphp_glue.c` calls slot register/unregister during ACPI namespace enumeration and bridge cleanup. Platform extensions such as IBM and Ampere Altra call attention register/unregister to support LED operations. User-space hotplug sysfs operations enter through the `hotplug_slot_ops` defined here.

## Risks
Only one attention provider is supported globally. If `try_module_get()` fails, `attention_info` is cleared, which disables future attention operations until a provider registers again. Slot naming relies on `_SUN` or glue-provided fallback values, so duplicate names can fail with `-EBUSY`.

## Test/Build Signals
Build signals include successful composition into the `acpiphp` object. Runtime signals include `acpiphp` version logging, successful `pci_hp_register()` messages for ACPI slots, functional enable/disable sysfs operations, correct power/latch/adapter status, and platform LED callback behavior when an extension is loaded.
