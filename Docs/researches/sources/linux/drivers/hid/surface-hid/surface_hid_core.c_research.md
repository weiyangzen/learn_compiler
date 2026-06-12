# Research: sources/linux/drivers/hid/surface-hid/surface_hid_core.c

## Purpose
`surface_hid_core.c` provides common HID low-level driver glue for Surface Aggregator HID transports. It validates descriptors, allocates/registers `struct hid_device`, dispatches raw HID requests to transport-specific ops, manages SSAM event notifier lifecycle, and exposes shared PM callbacks.

## Important APIs/Data Structures
The main exports are `surface_hid_device_add()`, `surface_hid_device_destroy()`, and `surface_hid_pm_ops`. The private `surface_hid_ll_driver` implements HID low-level callbacks: start, stop, open, close, parse, and raw_request. It operates on `struct surface_hid_device`, `struct surface_hid_descriptor`, `struct surface_hid_attributes`, and the ops table defined in `surface_hid_core.h`.

## Control Flow
Device add first loads and validates the HID descriptor, then loads attributes, allocates a HID device, populates bus/vendor/product/version/country/name/phys, attaches `surface_hid_ll_driver`, and calls `hid_add_device()`. Parse allocates the report descriptor buffer based on the validated HID descriptor and calls the transport `get_descriptor()` op before `hid_parse_report()`. Start registers the SSAM notifier; stop unregisters it, avoiding communication when a SSAM device has been hot-removed. Raw request dispatches supported output and feature report operations to transport ops. PM callbacks forward suspend/resume/freeze/poweroff/restore to HID driver helpers.

## Dependencies
The file depends on HID APIs, USB descriptor constants for HID descriptor types, unaligned accessors, SSAM controller APIs, and the structures in `surface_hid_core.h`.

## Integration Points
`surface_hid.c` and `surface_kbd.c` both construct `struct surface_hid_device` objects and rely on this core to register them with the HID subsystem. The core abstracts transport differences through `surface_hid_device_ops`.

## Risks
Descriptor validation is strict; firmware that deviates from expected descriptor length/type/count is rejected. Hot-remove handling only applies to SSAM devices, while platform devices are assumed not hot-removable. Raw requests return `-EIO` for unsupported combinations, so higher layers need to tolerate limited feature/output support.

## Test/Build Signals
Build requires the shared core symbol and HID/SSAM headers. Runtime signals include descriptor validation errors, HID registration failures, notifier registration/unregistration behavior, hot-remove paths, report descriptor parsing, raw feature/output requests, and PM callback forwarding.
