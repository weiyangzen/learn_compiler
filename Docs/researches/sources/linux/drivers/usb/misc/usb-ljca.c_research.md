# Research: sources/linux/drivers/usb/misc/usb-ljca.c

## Purpose

`usb-ljca.c` is the USB transport and auxiliary-device parent driver for Intel La Jolla Cove Adapter hardware. It enumerates GPIO, I2C, and SPI firmware clients over a bulk USB protocol, creates auxiliary devices for child drivers, exports transfer helpers in the `LJCA` namespace, and binds ACPI companions for platform integration.

## Important APIs and Data Structures

- `struct ljca_msg` is the packed firmware message header: client type, command, flags, length, and payload.
- `struct ljca_adapter` stores USB interface/device pointers, bulk pipes, RX URB/buffer, TX buffer, command completion, mutex/spinlock synchronization, child client list, disconnect flag, and reset handshake ID.
- `struct ljca_client` comes from `<linux/usb/ljca.h>` and is embedded around each auxiliary device.
- Exported APIs are `ljca_transfer`, `ljca_transfer_noack`, `ljca_register_event_cb`, and `ljca_unregister_event_cb`.
- Enumeration descriptors include `ljca_gpio_descriptor`, `ljca_i2c_descriptor`, and `ljca_spi_descriptor`.

## Control Flow

Probe allocates the adapter, TX/RX buffers, mutex, spinlock, completion, and RX URB; discovers the first bulk-in and bulk-out endpoints; submits the RX URB before client enumeration; and then runs `ljca_enumerate_clients`. Enumeration first performs a management reset handshake, then queries GPIO, I2C, and SPI descriptors and creates auxiliary devices named `ljca-gpio`, `ljca-i2c`, and `ljca-spi` with platform data derived from firmware descriptors.

Commands are sent through `ljca_send`, which serializes transfers with `adap->mutex`, fills the TX header under spinlock, optionally waits for an ACK completion, uses runtime PM around the bulk OUT transfer, and copies response data from the RX callback into the external buffer. `ljca_recv` validates incoming message length; messages with `LJCA_ACK_FLAG` complete the pending command, while other messages are dispatched as events to the matching client callback. Disconnect marks the adapter disconnected, kills the RX URB, removes auxiliary children in reverse order, frees the URB, and destroys the mutex.

## Dependencies

The driver depends on the USB core, auxiliary bus, ACPI helpers, runtime PM, completions, spinlocks, mutexes, unaligned little-endian helpers, bitmap helpers, and the public LJCA USB header. It assumes firmware messages fit in 64-byte packets and that the first bulk-in/out endpoints implement the LJCA protocol.

## Integration Points

- USB binding is for Intel VID/PID `0x8086:0x0b63`.
- Auxiliary devices are the integration boundary for GPIO, I2C, and SPI LJCA child drivers.
- Exported `LJCA` symbols are the runtime transport API used by those child drivers.
- ACPI companion binding maps known LJCA or USBIO-style HIDs and UIDs to auxiliary devices.
- Autosuspend is enabled on the USB device with a short delay after successful enumeration.

## Risks

The adapter supports only one serialized command at a time, so response matching relies on the current TX header. Event dispatch assumes only one client of a type registers callbacks, which is documented in the code and could be limiting for future firmware. Enumeration failure tears down already-created auxiliary devices, and child lifetime must stay aligned with disconnect handling. SPI enumeration treats timeout as normal, so real SPI firmware faults that manifest as timeouts may be silently ignored.

## Test and Build Signals

Build signals include successful compilation with `<linux/usb/ljca.h>` and auxiliary bus support. Runtime signals include successful RX URB submission, reset handshake echo match, creation of GPIO/I2C/SPI auxiliary devices, ACPI companion association on supported systems, and working exported transfer calls from child drivers. Negative signals include `bulk endpoints not found`, ACK mismatches, enumeration descriptor size mismatches, command timeouts, and RX URB resubmission errors.
