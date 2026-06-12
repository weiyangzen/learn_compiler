# Research: sources/linux/drivers/xen/acpi.c

## Purpose
`acpi.c` provides Xen Dom0 ACPI helper functions. It notifies Xen about ACPI sleep transitions and exposes helpers to translate PCI ACPI routing information into GSIs and to register an SBDF-to-GSI callback.

## Important APIs/data structures
Exported APIs are `xen_acpi_notify_hypervisor_sleep()`, `xen_acpi_notify_hypervisor_extended_sleep()`, `xen_acpi_get_gsi_info()`, `xen_acpi_register_get_gsi_func()`, and `xen_acpi_get_gsi_from_sbdf()`. A local `struct acpi_prt_entry` mirrors ACPI PCI routing table data. The SBDF callback is protected by `get_gsi_from_sbdf_lock`.

## Control flow
Sleep notification builds a `XENPF_enter_acpi_sleep` platform op, validates that sleep control values fit the legacy or extended bit width, and calls Xen. GSI lookup validates inputs, obtains PCI interrupt pin routing through ACPI, allocates link IRQs when needed, chooses default polarity based on IRQ model, and returns GSI/trigger/polarity. Callback registration updates a function pointer under write lock; lookup calls it under read lock.

## Dependencies
The file depends on PCI, ACPI PCI IRQ routing, Xen platform hypercalls, `xen/acpi.h`, and read/write locks.

## Integration points
ACPI sleep code can call the sleep notification hooks so Xen participates in platform suspend. Xen PCI passthrough or IRQ setup code can use the GSI helpers. External Xen ACPI code can register an SBDF resolver.

## Risks
The sleep helper ignores the hypercall return and returns `1` after attempting notification unless bit-width validation fails. Bad ACPI routing data maps to `-EINVAL`, which may obscure root causes. The callback registration allows only one global provider.

## Test/build signals
Build requires `CONFIG_XEN_ACPI`, ACPI, and PCI for the GSI helper path. Tests should cover legacy and extended sleep values, bit-width warnings, PCI devices with direct PRT entries and link devices, GIC vs non-GIC polarity defaults, and callback registration/lookup.
