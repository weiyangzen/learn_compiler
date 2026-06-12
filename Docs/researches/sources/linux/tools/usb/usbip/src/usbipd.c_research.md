# Research: sources/linux/tools/usb/usbip/src/usbipd.c

## Purpose

`usbipd.c` implements the USB/IP daemon that lists and exports physical USB devices or vUDC gadgets to remote clients.

## Important APIs/Data Structures

Important functions include `recv_pdu()`, `recv_request_import()`, `send_reply_devlist()`, `process_request()`, `listen_all_addrinfo()`, `do_standalone_mode()`, and `main()`.

## Control Flow

`main()` parses daemon, address-family, device-mode, pid, debug, and port options, selects `host_driver` or `device_driver`, then `do_standalone_mode()` opens the driver, daemonizes if requested, binds listening sockets, polls them, forks per accepted connection, refreshes device state, and handles devlist/import PDUs.

## Dependencies

It depends on sockets, poll, signals, optional TCP wrappers, usbip network helpers, generic host-driver APIs, and root/sysfs access to the relevant kernel modules.

## Integration Points

It is the server peer for `usbip list -r` and `usbip attach`; in `--device` mode it exports vUDC gadgets built through ConfigFS or legacy gadget mechanisms.

## Risks

Each request is handled in a forked child and daemon signal handling is simple. Access control exists only when built with libwrap. Exporting passes a live socket fd to the kernel, so status and fd lifetime are critical.

## Test/Build Signals

Build signals include optional `HAVE_LIBWRAP`. Runtime signals include listening messages, successful devlist/import request logs, pid-file creation/removal, and client attach success.
