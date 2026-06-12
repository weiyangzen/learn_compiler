# Research: sources/linux/drivers/input/mouse/vsxxxaa.c

## Purpose

This file implements a serio RS232 input driver for DEC VSXXX-AA/GA mice and VSXXX-AB tablets. It buffers serial bytes, recognizes relative, absolute, and power-on-reset packet formats, reports input events, and configures the device after self-test.

## Important APIs/Data Structures

- `struct vsxxxaa` stores the input device, serio port, packet buffer, version/country/type fields, name, and physical path.
- Packet constants classify header bytes as relative (`0x80`), absolute/tablet (`0xc0`), or power-on-reset (`0xa0`) packets.
- Buffer helpers `vsxxxaa_queue_byte()`, `vsxxxaa_drop_bytes()`, `vsxxxaa_check_packet()`, and `vsxxxaa_parse_buffer()` maintain synchronization.
- Packet handlers `vsxxxaa_handle_REL_packet()`, `vsxxxaa_handle_ABS_packet()`, and `vsxxxaa_handle_POR_packet()` decode data and report input events.
- The serio driver callbacks are `vsxxxaa_connect()`, `vsxxxaa_interrupt()`, and `vsxxxaa_disconnect()` registered via `module_serio_driver()`.

## Control Flow

- Connect allocates private/input objects, initializes one input device with key, relative, and absolute capabilities, opens the serio port, sends `T` to request self-test, then registers the input device.
- Every received serial byte is queued by `vsxxxaa_interrupt()` and passed to `vsxxxaa_parse_buffer()`.
- The parser drops bytes until a header byte is aligned, checks whether enough bytes exist for a known packet type, validates that only the first byte has the header bit, and invokes the matching handler.
- Relative packets report three buttons and REL_X/REL_Y; absolute packets report tablet buttons, BTN_TOUCH, ABS_X, and inverted ABS_Y; POR packets record version/country/type, report initial button state when errors are minor, and send `S`, `R`, and `L` commands to force standard/incremental/72Hz mode.
- Disconnect closes serio, unregisters input, and frees private state.

## Dependencies

- Depends on serio RS232 device matching, Linux input core, interrupt handling, delay helpers, module metadata, and memory allocation.
- Device matching requires `SERIO_RS232` with protocol `SERIO_VSXXXAA`.
- The driver assumes 4800 8O1 link semantics described in the file comments, but serial setup itself is outside this file.

## Integration Points

- Registers a serio driver named `vsxxxaa` and exposes a module alias through `MODULE_DEVICE_TABLE(serio, ...)`.
- Reports both mouse and tablet semantics through one input device, allowing the active hardware packet type to determine REL versus ABS output.
- Uses serio writes to configure the physical device after a POR/self-test response.

## Risks

- Packet resynchronization is heuristic; bad serial noise can drop bytes or delay recognition until another header appears.
- `vsxxxaa_check_packet()` detects stray header bytes inside packets, but repeated corruption can still flood logs or suppress events.
- The driver advertises both relative and absolute capabilities even though a concrete device may only use one mode.
- POR error handling treats values above `0x1f` as serious and does not report initial buttons, but still proceeds to send configuration commands.

## Test/Build Signals

- Build signal: serio module registration and input symbols compile.
- Probe signal: connect opens the serio port, sends self-test, and logs the detected DEC device type/version/country after a POR packet.
- Runtime signal: relative packets move REL_X/REL_Y, tablet packets update ABS_X/ABS_Y and BTN_TOUCH, and hotplug/self-test packets trigger standard-mode configuration.
- Failure signal: repeated "Dropping a byte" or "Need to drop" logs indicate serial framing or packet synchronization problems.
