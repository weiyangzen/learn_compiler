# Research: sources/linux/tools/usb/usbip/src/usbip_attach.c

## Purpose

`usbip_attach.c` implements `usbip attach`, connecting to a remote usbip daemon, requesting a device import, and attaching it to local `vhci_hcd`.

## Important APIs/Data Structures

`usbip_attach()`, `usbip_attach_usage()`, `record_connection()`, `query_import_device()`, and `import_device()` are the key functions.

## Control Flow

The command parses remote host and busid/device id, opens a TCP connection, sends `OP_REQ_IMPORT`, receives and validates the import reply, opens vhci, finds a free compatible port, writes the attach command, closes vhci, and records remote connection metadata under `VHCI_STATE_PATH`.

## Dependencies

It depends on usbip network PDUs, vhci driver APIs, POSIX sockets/files, and the remote `usbipd` protocol.

## Integration Points

It pairs with `usbipd.c` import handling and with `vhci_driver.c` sysfs control.

## Risks

If recording the connection fails after attach, the port is still attached but later `usbip port` output may lack remote metadata. Socket ownership transfers to the kernel after attach, so close ordering matters.

## Test/Build Signals

Runtime success is a zero exit, a new occupied vhci port, and a `/var/run/vhci_hcd/portN` record for display.
