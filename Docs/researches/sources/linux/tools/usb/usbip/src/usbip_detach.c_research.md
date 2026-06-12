# Research: sources/linux/tools/usb/usbip/src/usbip_detach.c

## Purpose

`usbip_detach.c` implements `usbip detach`, detaching an imported USB device from a local vhci port.

## Important APIs/Data Structures

`usbip_detach()`, `usbip_detach_usage()`, and `detach_port()` are the important functions.

## Control Flow

The command parses and validates a numeric port, opens the vhci driver, confirms the port exists and is not already empty, removes the saved port state file, writes the detach command to sysfs, and closes the driver.

## Dependencies

It depends on vhci driver state, `/var/run/vhci_hcd` records, ctype parsing, and sysfs detach support.

## Integration Points

It reverses `usbip attach` and updates the state used by `usbip port`.

## Risks

State files are removed before sysfs detach success is confirmed. Invalid or already-empty ports return errors or informational messages depending on state.

## Test/Build Signals

Success is `Port N is now detached`, an empty vhci port, and removed connection metadata.
