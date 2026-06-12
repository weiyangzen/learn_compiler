# Research: sources/linux/tools/usb/usbip/libsrc/usbip_common.c

## Purpose

`usbip_common.c` implements shared formatting, logging state, sysfs attribute readers, USB device/interface readers, and usb.ids formatting wrappers.

## Important APIs/Data Structures

`usbip_speed_string()`, `usbip_status_string()`, `usbip_op_common_status_string()`, `dump_usb_device()`, `dump_usb_interface()`, `read_attr_value()`, `read_usb_device()`, `read_usb_interface()`, and name wrappers are the important APIs.

## Control Flow

The read helpers pull attributes from libudev devices, parse numeric fields, populate packed usbip device/interface structs, and format debug output using usb.ids lookups. Name lifecycle calls delegate to `names.c`.

## Dependencies

It depends on libudev, Linux USB speed/status constants, `linux/usbip.h`, `names.c`, and global `udev_context` supplied by the active driver.

## Integration Points

Both host and vhci driver code use these structures for usbip protocol PDUs and user-visible list/port output.

## Risks

Some sysfs attributes can be absent during configuration changes and are tolerated only for specific names. `sscanf` and string copies depend on sysfs formats and buffer limits.

## Test/Build Signals

Build signals require libudev. Runtime signals are correct device metadata in `usbip list -l`, remote devlist replies, and useful debug dumps with `--debug`.
