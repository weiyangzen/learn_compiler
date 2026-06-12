# Research: sources/linux/include/acpi/acpi_bus.h

## Purpose
`acpi_bus.h` defines the Linux ACPI bus interface: ACPI device representation, driver registration, scan and hotplug hooks, method evaluation helpers, power/wakeup state, fwnode integration, dependency tracking, and physical-device binding. It is the bridge between ACPICA handles/objects and Linux `struct device` infrastructure.

## Important APIs/data structures
Major data structures include `struct acpi_handle_list`, `struct acpi_scan_handler`, `struct acpi_hotplug_profile`, `struct acpi_hotplug_context`, `struct acpi_driver`, `struct acpi_device`, `struct acpi_data_node`, `struct acpi_bus_event`, `struct acpi_bus_type`, and `struct acpi_pci_root`. The header also defines nested state structures for `_STA`, PNP IDs, power states, wakeup GPEs, performance states, `_DSD` properties, software nodes, and ACPI dependency data. Important helpers include `acpi_evaluate_integer()`, `acpi_evaluate_reference()`, `acpi_has_method()`, `acpi_execute_simple_method()`, `_DSM` helpers, `acpi_bus_register_driver()`, `module_acpi_driver()`, `acpi_bind_one()`, `acpi_dma_configure()`, `acpi_dev_hid_uid_match()`, and ACPI device iteration macros.

## Control flow
The runtime pattern starts with ACPI scan creating `struct acpi_device` instances around ACPICA handles, populating status, PNP IDs, power/wakeup data, and fwnodes. Scan handlers and ACPI drivers then match IDs, attach to devices, and receive hotplug or notification callbacks. Power-management callers update ACPI power states and wake capabilities, while device-core code binds physical Linux devices to ACPI companions.

## Dependencies
The file depends on Linux core headers for `struct device`, `struct kobject`, `struct completion`, `struct mutex`, property entries, lists, modules, notifier blocks, PM, DMA, and fwnode operations. It also depends on ACPICA types and objects such as `acpi_handle`, `acpi_status`, `union acpi_object`, `struct acpi_buffer`, `acpi_notify_handler`, and global `acpi_gbl_FADT`.

## Integration points
Integration is broad: ACPI scan, driver model matching, sysfs/procfs exposure, device properties, software nodes, GPIO mappings, PCI root handling, DMA/IOMMU setup, wakeup/PM, hotplug, netlink events, and dependency-based enumeration all touch this header. It is the Linux-facing entry point for drivers that bind by ACPI HID/CID or need ACPI companion data.

## Risks
Many APIs are conditional on `CONFIG_ACPI`, `CONFIG_PM`, architecture quirks, or feature configs, so callers must handle stub behavior. Reference management is explicit for iterator helpers that require `acpi_dev_put()`. Status, power, and dependency bits are shared state, so lock discipline and lifetime rules matter. Generic-selection UID matching must distinguish integer zero from `NULL`.

## Test/build signals
Build signals include allmodconfig-style coverage with `CONFIG_ACPI` enabled and disabled, plus PM and architecture-quirk combinations. Runtime signals include ACPI scan success, driver matching by HID/UID, hotplug events, wakeup configuration, `_DSM` type filtering, ACPI companion binding, and correct behavior of device iterators without reference leaks.
