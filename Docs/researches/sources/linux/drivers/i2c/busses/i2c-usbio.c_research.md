# Research: sources/linux/drivers/i2c/busses/i2c-usbio.c

## Purpose
`i2c-usbio.c` exposes Intel USBIO I2C bus descriptors as Linux I2C adapters over the auxiliary bus. It wraps USBIO bulk packet commands for bus init, read/write chunks, and bus uninit.

## Important APIs/Data Structures
`struct usbio_i2c` embeds an `i2c_adapter`, stores the auxiliary device, shared RW buffer, quirks, speed, and USBIO TX/RX buffer sizes. The driver uses USBIO packet structures from `<linux/usb/usbio.h>`, ACPI HID binding, speed tables, and two adapter quirk profiles.

## Control Flow
Probe reads platform bus descriptors, binds ACPI companion IDs, queries buffer sizes and quirks, allocates one max-sized RW buffer, derives max speed, applies ACPI bus speed, configures adapter quirks/name/fwnode, and registers the adapter. `usbio_i2c_xfer()` acquires the USBIO device, initializes the bus for the first message address, runs each message via read/write helpers, uninitializes, and releases.

## Dependencies
The file depends on the auxiliary bus, USBIO core APIs (`usbio_bulk_msg`, acquire/release, quirks), ACPI speed discovery, and I2C core adapter registration.

## Integration Points
The driver matches `usbio.usbio-i2c`. It clears ACPI dependencies after adapter registration so child devices can enumerate. `device_set_node()` attaches the auxiliary fwnode to the adapter.

## Risks
Chunked transfers depend on TX/RX buffer lengths being larger than `I2C_RW_OVERHEAD`; under-sized descriptors would underflow chunk calculations. Some write-chunk behavior changes with `USBIO_QUIRK_I2C_USE_CHUNK_LEN`. The adapter forbids repeated starts and zero-length transfers, which may surprise generic I2C clients.

## Test/Build Signals
Build needs USBIO namespace imports and auxiliary bus support. Runtime signals include invalid/missing platform data, speed clamp warnings, adapter registration failure, bulk short responses (`-EIO`), and quirk-specific 52-byte limits.
