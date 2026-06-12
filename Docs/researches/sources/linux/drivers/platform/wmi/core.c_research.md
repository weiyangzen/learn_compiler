# Research: sources/linux/drivers/platform/wmi/core.c

## Purpose
This file implements the ACPI-WMI mapper core: it parses firmware `_WDG` blocks under PNP0C14 devices, creates Linux WMI bus devices, exports legacy and device-centric WMI APIs, handles WMI notifications, and registers the WMI bus/class.

## Important APIs/data structures
`struct guid_block` mirrors each 20-byte firmware `_WDG` entry. `struct wmi_block` wraps a public `struct wmi_device` with the GUID block, owning ACPI device, notify lock, legacy notify handler, driver-ready state, and internal flags. Exported APIs include legacy GUID-string functions such as `wmi_instance_count()`, `wmi_evaluate_method()`, `wmi_query_block()`, `wmi_set_block()`, `wmi_install_notify_handler()`, and `wmi_has_guid()`, plus WMI-device APIs such as `wmidev_instance_count()`, `wmidev_invoke_method()`, `wmidev_query_block()`, `wmidev_set_block()`, and WMI driver registration helpers. The bus exposes sysfs attributes for GUID, modalias, instance count, expensive flag, object ID, setable state, and notify ID.

## Control flow
`acpi_wmi_init()` registers the class, bus, and ACPI platform driver. Probe creates a per-mapper `wmi_bus-*` class device, installs an ACPI notify handler, and calls `parse_wdg()`. `_WDG` parsing walks each GUID block, rejects zero-instance blocks, classifies it as event/method/data, validates required ACPI methods, assigns IDs and names, and adds child WMI devices after linking them to the platform mapper. Driver probe enables expensive/event devices, arranges devres disable, calls the WMI driver's probe, and finally marks the driver ready for notifications. Notifications scan child devices by notify ID, evaluate `_WED` when event data exists, dispatch to new and legacy handlers under `notify_lock`, and generate an ACPI netlink event. Remove unregisters child devices in reverse and frees WMI IDs.

## Dependencies
The core depends on ACPI object evaluation, ACPI platform-device enumeration, Linux device/bus/class infrastructure, sysfs, IDA allocation, GUID parsing, rwsems, WMI public headers, and the local marshalling/string helpers declared in `internal.h`.

## Integration points
The ACPI match table binds PNP0C14/pnp0c14 mapper devices. Vendor drivers register on the `wmi` bus through `__wmi_driver_register()`, match via WMI GUID modaliases, and consume `struct wmi_device`. Legacy platform drivers still use GUID-string exported symbols. `marshalling.c` is used to convert ACPI objects into `struct wmi_buffer` data for new APIs and event callbacks.

## Risks
Duplicate GUIDs are hidden from legacy APIs and from singleton drivers unless `no_singleton` is set, so driver authors must choose the correct model. Firmware quirks are common: missing expensive-control methods are ignored, data blocks with missing `WQxx` are skipped, no-argument query methods are detected dynamically, and `_WED` is evaluated even without consumers to drain firmware event queues. Notify dispatch relies on `driver_ready` and `notify_lock` to avoid shutdown races. String WMI methods require extra marshalling and can fail with size or encoding errors.

## Test/build signals
Build requires `CONFIG_ACPI_WMI`; initialization uses `subsys_initcall_sync`. Runtime signals include `/sys/class/wmi_bus/wmi_bus-*`, WMI child modaliases, driver binding by GUID, exported API behavior, event delivery through WMI driver callbacks and legacy handlers, and KUnit coverage of the marshalling/string helpers used by the core.
