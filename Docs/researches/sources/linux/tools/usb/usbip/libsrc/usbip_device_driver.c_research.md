# Research: sources/linux/tools/usb/usbip/libsrc/usbip_device_driver.c

## Purpose

`usbip_device_driver.c` implements the usbip host-driver backend for virtual USB device controller (`usbip-vudc`) gadgets.

## Important APIs/Data Structures

`device_driver` is the exported `struct usbip_host_driver`. Internally, `read_usb_vudc_device()` converts a vUDC device descriptor into `struct usbip_usb_device`, and `is_my_device()` recognizes `USB_UDC_NAME=usbip-vudc`.

## Control Flow

Opening the driver initializes the generic exported-device list over the `udc` subsystem. Device reads locate the platform parent, read `dev_desc`, translate descriptor fields and current speed, and expose the platform sysname as the busid.

## Dependencies

It depends on libudev, Linux USB descriptor definitions, endian helpers, the generic host common layer, and `usbip-vudc` sysfs attributes.

## Integration Points

`usbipd --device` selects `device_driver` to export ConfigFS or legacy gadgets over USB/IP instead of physical USB devices.

## Risks

The code assumes a readable binary `dev_desc` file and a parent platform device. Interface details are not exported for vUDC devices. Speed name matching is string-based.

## Test/Build Signals

Runtime signals are `usbipd --device` discovering vUDC instances and `usbip list -r` showing gadget descriptors.
