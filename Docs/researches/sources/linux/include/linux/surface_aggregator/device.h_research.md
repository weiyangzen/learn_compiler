# Research: sources/linux/include/linux/surface_aggregator/device.h

## Purpose
This header defines the Surface Aggregator bus and client-device interface. It lets non-ACPI or non-platform Surface devices appear as Linux driver-model devices backed by an SSAM controller.

## Important APIs/Data Structures
Important types include `enum ssam_device_domain`, `enum ssam_virtual_tc`, `struct ssam_device_uid`, `struct ssam_device`, and `struct ssam_device_driver`. Device ID construction uses `SSAM_DEVICE()`, `SSAM_VDEV()`, and `SSAM_SDEV()` with wildcard target, instance, and function constants. Driver and device helpers include `is_ssam_device()`, `to_ssam_device()`, `ssam_device_id_match()`, `ssam_device_alloc()`, `ssam_device_add()`, `ssam_device_remove()`, `ssam_device_get()`, `ssam_device_put()`, `ssam_device_driver_register()`, and `module_ssam_device_driver()`.

## Control Flow
Firmware child nodes can be registered under a parent with `ssam_register_clients()` or `ssam_device_register_clients()`. Driver matching compares a device UID against a match table and binds via `probe`/`remove`. Client request macros wrap multi-device controller request helpers and fill target and instance IDs from `sdev->uid`. Notifier wrappers check hot-removal before enabling events and suppress event-disable commands during unregister when a device was hot-removed.

## Dependencies
The header depends on `linux/device.h`, `linux/mod_devicetable.h`, `linux/property.h`, `linux/types.h`, and `controller.h`. It also depends on the generated SSAM device ID layout from module device tables.

## Integration Points
This is the bridge between the SSAM controller API and Linux's driver core. It integrates with firmware nodes, module driver registration, match tables, controller-backed requests, and event notifiers.

## Risks
Wildcard macros use compile-time expressions and expect valid 8-bit values or the documented wildcard constants. `to_ssam_device()` assumes the caller already verified the type. Hot-removal checks are advisory because removal can race with communication. Client request macros inherit the response-size and stack-buffer risks from `controller.h`.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_SURFACE_AGGREGATOR_BUS`, proving the real and stubbed paths both type-check. Runtime signals include correct modalias matching, successful client registration from firmware nodes, probe/remove ordering, and avoided EC timeouts after hot-removal.
