# Research: sources/linux/drivers/platform/x86/lenovo/wmi-camera.c

## Purpose
This file implements the Lenovo WMI camera shutter button driver for WMI event GUID `50C76F1F-D8E4-D895-0A3D-62F4EA400013`. It converts one-byte firmware camera shutter events into the Linux input switch `SW_CAMERA_LENS_COVER`.

## Important APIs/Data Structures
`struct lenovo_wmi_priv` stores the lazily allocated `input_dev` and a `notify_lock` mutex. `camera_shutter_input_setup()` allocates/registers the input device and seeds the initial switch state. The WMI driver uses `struct wmi_driver`, `.notify`, `.probe`, `.remove`, `.min_event_size`, and `MODULE_DEVICE_TABLE(wmi, ...)`.

## Control Flow
Probe allocates private data and initializes the mutex. `lenovo_wmi_notify()` validates that the ACPI object is a one-byte buffer, interprets `0` as camera closed and `1` as camera open, then serializes handling with `notify_lock`. The input device is created on first valid event, then later events update `SW_CAMERA_LENS_COVER` and call `input_sync()`. Remove unregisters the input device and destroys the mutex.

## Dependencies
The driver depends on ACPI/WMI event delivery, the input subsystem, mutex helpers, and cleanup guards. It has no dependency on the other Lenovo WMI helper modules.

## Integration Points
It exposes a host-bus input switch to userspace. The WMI core matches the event GUID and calls the driver's notify hook. `PROBE_PREFER_ASYNCHRONOUS` and `no_singleton` allow asynchronous and multi-instance WMI probing.

## Risks
The input device is not registered until the first valid event, so userspace may not see a device before a firmware notification occurs. Invalid object type, length, or camera mode is logged and ignored. If input registration fails on the first event, later valid events retry setup.

## Test/Build Signals
Build coverage requires WMI and input headers plus `SW_CAMERA_LENS_COVER`. Runtime smoke tests are WMI device binding, receipt of one-byte events, creation of `Lenovo WMI Camera Button`, and correct switch values for mode `0` and `1`.
