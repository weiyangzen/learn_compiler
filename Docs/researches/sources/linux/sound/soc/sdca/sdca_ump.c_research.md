# Research: sources/linux/sound/soc/sdca/sdca_ump.c

## Purpose
This file provides generic SDCA UMP buffer helpers used by HID and FDL flows. It checks/transfers buffer ownership, reads messages from device-level buffer memory, writes messages into device-level buffer memory, updates offset/length controls, and schedules/cancels UMP timeouts.

## Important APIs/Data Structures
Exported APIs are `sdca_ump_get_owner_host()`, `sdca_ump_set_owner_device()`, `sdca_ump_read_message()`, `sdca_ump_write_message()`, `sdca_ump_cancel_timeout()`, and `sdca_ump_schedule_timeout()`. The helpers use `struct sdca_function_data`, `struct sdca_entity`, `struct sdca_control`, SDCA message-offset ranges, and both device-level and function-level regmaps.

## Control Flow
Ownership helpers read or write the owner control for an entity/control pair. `sdca_ump_read_message()` reads the current message offset and length controls, validates them against the message-offset range's buffer start/length, allocates a buffer, and raw-reads the message from the device regmap. `sdca_ump_write_message()` validates range and direct UMP mode, raw-writes data to the device regmap, then writes offset and length controls in the function regmap.

Timeout helpers simply cancel or queue delayed work on the default workqueue when a nonzero microsecond timeout is supplied.

## Dependencies
The file depends on regmap raw read/write, SDCA parser range helpers, SoundWire SDCA register encoding, and workqueue delay conversion. It assumes direct UMP mode for writes; indirect modes are rejected.

## Integration Points
`sdca_hid.c` uses read-side helpers to fetch HID reports. `sdca_fdl.c` uses write-side helpers to send software-file chunks and ownership helpers to coordinate with the device. `sdca_interrupts.c` passes both device and function regmaps through interrupt data for these consumers.

## Risks
Read error after allocating `*msg` leaves cleanup to the caller's `__free(kfree)` pattern in current users; new callers must handle ownership carefully. Only direct UMP mode is supported for writes. Bounds checking depends on correctly parsed message-offset ranges.

## Test/Build Signals
Build with `SND_SOC_SDCA`. Runtime signals include successful owner transitions, valid message length/offset checks, correct HID input report reads, successful FDL payload writes, and timeout work firing only on stalled FDL transactions.
