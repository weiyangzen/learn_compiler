# Research: sources/linux/drivers/usb/serial/cypress_m8.c

## Purpose
This file implements USB serial support for Cypress M8 HID-to-serial devices, including DeLorme Earthmate GPS, Cypress HID->COM adapters, Nokia CA-42 V2, FRWD, Powercom UPS, and related devices. It communicates through HID-style interrupt reports rather than normal bulk serial endpoints.

## Important APIs/Data Structures
- `struct cypress_private` stores chip type, statistics, write FIFO, URB intervals, communication-health flag, line-control bits, current status/config, throttle flags, packet format, baud rate, and modem-status history.
- Three `usb_serial_driver` instances cover Earthmate, HIDCOM, and Nokia CA-42 V2 variants.
- `cypress_serial_control()` sends or retrieves five-byte HID feature reports for baud and line settings.
- `cypress_send()` builds interrupt-out packets using either separated count (`packet_format_1`) or packed count (`packet_format_2`).
- `cypress_read_int_callback()` decodes interrupt-in packets, modem status, carrier changes, parity error indication, throttling, and tty delivery.

## Control Flow
Port probe verifies interrupt endpoints, allocates private state and the write FIFO, optionally resets the USB configuration, chooses packet format from endpoint size, records polling intervals, and sets chip-specific quirks. Open clears endpoint halts, resets statistics, sends pending line-control state, applies termios, fills and submits the interrupt-in URB. Writes either queue bytes in the FIFO or force an immediate line-control command, then `cypress_send()` submits an interrupt-out URB if none is active. Write completion clears the in-use flag and sends more buffered data. Read completion decodes status and payload length, updates modem counters, handles hangup on carrier loss, pushes payload data, and resubmits unless throttled or marked dead.

## Dependencies
The driver depends on USB serial core callbacks, tty termios/flip-buffer APIs, `kfifo`, spinlocks, HID class feature-report requests defined in `cypress_m8.h`, and unaligned little-endian helpers.

## Integration Points
The driver registers multiple USB serial personalities in one module with a combined USB ID table. It integrates with generic tty modem-control waits through `usb_serial_generic_tiocmiwait`, while implementing its own interrupt-driven read/write path and throttling behavior.

## Risks
Several device quirks are critical: some Earthmate variants crash on `GET_CONFIG`, FRWD hangs if reset while configured, low-speed parts cannot safely exceed 4800 baud unless `unstable_bauds` is set, and packet format differs by endpoint size and device family. On repeated control or URB failures the driver marks the port dead, requiring reconnect or reinitialization. Unsupported termios features such as CMSPAR and CRTSCTS are cleared.

## Test/Build Signals
Build signal is `CONFIG_USB_SERIAL_CYPRESS_M8` producing `cypress_m8.o`. Runtime signals include successful HID feature-report configuration, interrupt URB polling at expected intervals, correct packet-format decoding, working DTR/RTS and modem status reporting, throttling/unthrottling behavior, Earthmate 4800-baud defaults, and useful stats output when the `stats` module parameter is enabled.
