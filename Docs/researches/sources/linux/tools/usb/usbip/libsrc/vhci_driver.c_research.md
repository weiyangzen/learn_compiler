# Research: sources/linux/tools/usb/usbip/libsrc/vhci_driver.c

## Purpose

`vhci_driver.c` manages the client-side virtual host controller interface used to attach, detach, refresh, and display imported USB/IP devices.

## Important APIs/Data Structures

`usbip_vhci_driver_open()`, `usbip_vhci_driver_close()`, `usbip_vhci_refresh_device_list()`, `usbip_vhci_get_free_port()`, `usbip_vhci_attach_device2()`, `usbip_vhci_attach_device()`, `usbip_vhci_detach_device()`, and `usbip_vhci_imported_device_dump()` are the public APIs.

## Control Flow

Opening creates a libudev context, finds `platform/vhci_hcd.0`, reads `nports`, counts controllers, allocates a flexible driver object, and parses `status` attributes into imported-device entries. Attach/detach write commands to sysfs attributes; port dumps read saved connection records and print device metadata.

## Dependencies

It depends on libudev, vhci_hcd sysfs attributes, `/var/run/vhci_hcd` state files, network-service formatting constants, and sysfs write helpers.

## Integration Points

`usbip attach`, `detach`, and `port` all use this file to control the kernel `vhci_hcd` module.

## Risks

Status parsing assumes the kernel sysfs format. State-file reads validate field lengths but still depend on files created by `usbip_attach.c`. SuperSpeed devices require matching hub-speed ports.

## Test/Build Signals

Runtime signals are successful `vhci_hcd` discovery, free-port selection, sysfs attach/detach writes, and accurate `usbip port` output.
