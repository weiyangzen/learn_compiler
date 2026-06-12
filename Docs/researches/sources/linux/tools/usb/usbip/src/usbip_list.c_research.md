# Research: sources/linux/tools/usb/usbip/src/usbip_list.c

## Purpose

`usbip_list.c` implements `usbip list` for remote exportable devices, local physical devices, and local vUDC gadget devices.

## Important APIs/Data Structures

`usbip_list()`, `usbip_list_usage()`, `list_exported_devices()`, `get_exported_devices()`, `list_devices()`, and `list_gadget_devices()` are the key functions.

## Control Flow

The command initializes usb.ids names, parses mode options, then either connects to a remote daemon and receives `OP_REP_DEVLIST`, enumerates local USB devices with libudev, or enumerates platform devices bound to `usbip-vudc`.

## Dependencies

It depends on libudev, usbip network helpers, Linux USB descriptor definitions, endian conversion, and usb.ids name lookup.

## Integration Points

Remote listing consumes `usbipd` devlist replies; local listing informs `usbip bind`; gadget listing supports device-mode export.

## Risks

The gadget path formats `idProduct_buf` using `idVendor` in the current source, which can misreport product IDs. Local enumeration skips devices already attached to vhci.

## Test/Build Signals

Signals include meaningful local/remote list output, parsable mode fields, and clean failure when remote connection or sysfs attributes are unavailable.
