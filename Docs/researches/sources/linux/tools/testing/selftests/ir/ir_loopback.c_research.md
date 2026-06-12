# Research: sources/linux/tools/testing/selftests/ir/ir_loopback.c

## Purpose

`ir_loopback.c` sends randomized LIRC scancodes through an `rc-loopback` write device and verifies that the paired read device decodes the same protocol and scancode for many infrared protocols.

## Important APIs and Data Structures

- `protocols[]` maps `enum rc_proto` values to protocol names, valid scancode masks, and decoder names to enable in sysfs.
- `lirc_open()` finds the `/dev/lirc*` node associated with a `/sys/class/rc/rcN` device.
- The main path uses `LIRC_SET_REC_MODE`, `LIRC_SET_SEND_MODE`, `LIRC_MODE_SCANCODE`, `struct lirc_scancode`, `poll()`, `read()`, and `write()`.
- Kselftest helpers count pass/fail/error outcomes.

## Control Flow

The program expects write and read rc device names. It opens the read device in scancode receive mode, opens the write device in scancode send mode, opens the read device's `protocols` sysfs file, and iterates all supported protocol definitions. For each protocol it enables the matching decoder, generates ten masked scancodes, skips invalid protocol-specific bit patterns, writes the scancode to the transmit LIRC fd, polls the receive fd, reads the decoded scancode, and compares protocol plus scancode fields.

## Dependencies

It depends on Linux LIRC UAPI headers, `/sys/class/rc`, `/dev/lirc*`, the `rc-loopback` driver, decoder sysfs support, libc polling and file APIs, and `kselftest.h`.

## Integration Points

The companion `ir_loopback.sh` loads `rc-loopback`, discovers the rc device, and calls this helper with the same loopback device for transmit and receive. The Makefile builds it as an extended helper rather than a direct test.

## Risks

Decoding is asynchronous, so timing and the fixed one-second poll matter. Random scancode generation can hit invalid protocol encodings, which the test filters for several protocols but may still expose edge cases. The program increments pass counts directly and reports decoding mismatches as errors, so result accounting depends on kselftest helper semantics.

## Test and Build Signals

Build success requires current LIRC headers. Runtime success is a pass exit after all decoded scancodes match, or a clear failure/error for missing devices, ioctl failures, unreadable decodes, or protocol/scancode mismatches.
