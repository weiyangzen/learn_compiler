# Research: sources/linux/tools/usb/usbip/src/usbip_port.c

## Purpose

`usbip_port.c` implements `usbip port`, displaying devices currently imported into local vhci ports.

## Important APIs/Data Structures

`usbip_port_show()` and `list_imported_devices()` are the key functions.

## Control Flow

The command initializes usb.ids names, opens the vhci driver, prints a header, iterates all vhci ports, dumps occupied imported devices, then closes state and frees names.

## Dependencies

It depends on usb.ids name lookup and vhci driver APIs.

## Integration Points

It reads state established by `usbip_attach.c` and live kernel state parsed by `vhci_driver.c`.

## Risks

Output quality depends on connection records under `VHCI_STATE_PATH`; missing records degrade host/busid details but still print remote bus/dev information.

## Test/Build Signals

Success is `Imported USB devices` output with each occupied port and product mapping.
