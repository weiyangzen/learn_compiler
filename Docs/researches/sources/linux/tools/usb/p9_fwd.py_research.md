# Research: sources/linux/tools/usb/p9_fwd.py

## Purpose

`p9_fwd.py` forwards length-prefixed 9PFS traffic between a USB 9p gadget interface and a TCP 9p server.

## Important APIs/Data Structures

The CLI has `list` and `connect` subcommands plus `--id`, `--path`, `--server`, `--port`, and verbosity options. `Forwarder` owns the PyUSB device, selected IN/OUT endpoints, TCP socket, hexdump logging, and packet counters.

## Control Flow

`main()` parses arguments and dispatches to `list_usb()` or `connect()`. `Forwarder.__init__()` finds a matching USB device, detaches storage interfaces if needed, claims the vendor 9p interface, opens a TCP socket, and then `connect()` repeatedly runs `c2s()`, `s2c()`, and periodic stats logging.

## Dependencies

It depends on Python 3, PyUSB (`usb.core`, `usb.util`), a libusb-accessible gadget, sysfs USB string files for listing, sockets, and the 9P message convention that the first four bytes are a little-endian size.

## Integration Points

It bridges a USB gadget interface with interface class/subclass/protocol `0xff/0xff/0x09` to a conventional TCP 9p server, usually port 564.

## Risks

Reads and writes assume well-formed length prefixes and can block if either side stalls. `socket.send()` is used without a send-all loop. Device selection by VID/PID alone can be ambiguous unless `--path` is used.

## Test/Build Signals

No build step is required. Test signals are successful `list` output for the target gadget, successful `connect`, increasing packet/byte counters, and no PyUSB timeout/error escalation beyond handled retries.
