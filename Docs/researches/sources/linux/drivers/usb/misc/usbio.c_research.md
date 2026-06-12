# Research: sources/linux/drivers/usb/misc/usbio.c

## Purpose

`usbio.c` is the Intel USBIO Bridge parent driver. It discovers GPIO banks and I2C buses exposed by USBIO firmware, creates auxiliary child devices for those functions, exports control and bulk messaging helpers in the `USBIO` namespace, and binds ACPI companions to auxiliary devices.

## Important APIs and Data Structures

- `struct usbio_device` stores USB device/interface pointers, quirk flags, control and bulk buffers/pipes, RX URB state, completion, child list, GPIO descriptors, and I2C bus descriptors.
- `struct usbio_client` wraps each `struct auxiliary_device`, a mutex, bridge pointer, and list node.
- Protocol structs include `usbio_protver`, `usbio_fwver`, and packet types from `<linux/usb/usbio.h>`.
- Exported APIs include `usbio_control_msg`, `usbio_bulk_msg`, `usbio_acquire`, `usbio_release`, `usbio_get_txrxbuf_len`, `usbio_get_quirks`, and `usbio_acpi_bind`.
- `usbio_add_client` creates auxiliary devices named by `USBIO_GPIO_CLIENT` or `USBIO_I2C_CLIENT`.

## Control Flow

Probe allocates bridge state, initializes control and bulk mutexes, stores quirks from the USB ID table, allocates an endpoint-zero control buffer, discovers first bulk-in and bulk-out endpoints, allocates TX/RX buffers, allocates and submits a persistent bulk RX URB, then performs control handshaking. The handshake sends `HS`, reads protocol and firmware versions, enumerates GPIO bank descriptors, and enumerates I2C bus descriptors. After enumeration it creates one GPIO auxiliary device and one I2C auxiliary device per bus.

`usbio_control_msg` serializes endpoint-zero packet exchange under the control mutex and runtime PM. `usbio_acquire` locks a client and the bridge bulk mutex, taking a runtime PM reference; `usbio_bulk_msg` must then be called with those locks held for request/response bulk transfers; `usbio_release` drops the locks and PM reference. The RX URB callback completes pending bulk responses and resubmits itself. Disconnect wakes waiters, sets every client bridge pointer to NULL under the client mutex, kills and frees the RX URB, and deletes/uninitializes auxiliary devices in reverse order.

## Dependencies

The driver depends on USB core APIs, auxiliary bus, ACPI, completions, mutexes with cleanup guards, exported USBIO protocol definitions, and runtime PM. It assumes firmware packets follow the USBIO header/length/flag contract and fit within endpoint max-packet buffers, with quirks adjusting sizes for specific devices.

## Integration Points

- USB IDs include Lattice NX40, Lattice NX33, Lattice NX33U, and Synaptics Sabre devices with per-device quirk flags.
- Auxiliary children are the integration point for USBIO GPIO and I2C drivers.
- Exported `USBIO` symbols form the child-driver transport API.
- `usbio_acpi_bind` maps auxiliary devices to ACPI child nodes by HID and UID matching.
- Supports autosuspend through the USB driver.

## Risks

Bulk messaging requires callers to respect the acquire/release lock protocol; misuse would violate lockdep assertions or race disconnect. The RX URB resubmits unconditionally except for unlink status, so repeated hardware errors can produce log noise. Disconnect must coordinate with auxiliary clients by nulling bridge pointers before freeing the parent; any child driver caching the parent outside exported helpers would be unsafe. Some enumeration helper calls ignore auxiliary device creation return values, so partial child creation errors may not abort probe.

## Test and Build Signals

Build signals include successful compilation with `<linux/usb/usbio.h>` and auxiliary bus support. Runtime success includes submitted RX URB, successful HS/protocol/firmware/enumeration control commands, creation of GPIO/I2C auxiliary devices, and functioning child-driver control/bulk transactions. Failure signals include missing bulk endpoints, short or unexpected control replies, descriptor length mismatches, bulk response timeouts, and child operations returning `-ENODEV` after disconnect.
