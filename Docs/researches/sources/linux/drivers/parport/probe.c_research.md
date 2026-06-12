# Research: sources/linux/drivers/parport/probe.c

## Purpose
`probe.c` reads and parses IEEE 1284 Device ID strings from parallel-port devices. It classifies connected devices, stores parsed manufacturer/model/class/command-set/description fields in `struct parport_device_info`, and logs a human-readable identification line.

## Important APIs and Data Structures
- `parport_device_id()` is the exported functional entry point in this file, taking a daisy-chain device number and caller buffer.
- `classes[]` maps IEEE 1284 class tokens to parport class descriptions.
- `parse_data()` tokenizes semicolon-separated Device ID fields and updates `port->probe_info[device + 1]`.
- `parport_read_device_id()` handles the low-level read, including broken length encodings and buffer truncation.

## Control Flow
`parport_device_id()` opens a daisy-chain pardevice, claims the port, negotiates back to compatibility mode, negotiates IEEE 1284 nibble Device ID mode, reads the Device ID bytes, returns the port to compatibility mode, parses the data when a payload is available, releases the port, and closes the device. The reader first consumes the two length bytes, tries big-endian/little-endian and off-by-two variants in increasing order, stops when the device reports no more data or a semicolon boundary is observed, and terminates the caller buffer.

## Dependencies
The file depends on the parport IEEE 1284 operations (`parport_open`, `parport_claim_or_block`, `parport_negotiate`, `parport_read`, `parport_release`, `parport_close`), string helpers for uppercasing, and allocation helpers for copied fields.

## Integration Points
Parsed probe data feeds `port->probe_info[]`, which is exposed by the parport proc/sysctl layer when IEEE 1284 support is enabled. Classification also affects logs and any higher-level code that inspects parport device class, manufacturer, or model metadata.

## Risks
Device ID implementations are often non-compliant; the code compensates for endian mistakes, short lengths, endless nibble streams, and missing semicolons, but malformed data can still produce partial metadata. `parse_data()` replaces existing strings and must keep ownership clear to avoid leaks. The function blocks while claiming/reading the port and must not be used from atomic context.

## Test and Build Signals
Good test signals include successful reads from compliant printers/scanners, graceful `-EIO` for broken lengths, no overrun with small buffers, and correct `/proc/sys/dev/parport/.../autoprobe*` output. Build coverage should include configurations with IEEE 1284 support, since the function relies on negotiated Device ID mode.
