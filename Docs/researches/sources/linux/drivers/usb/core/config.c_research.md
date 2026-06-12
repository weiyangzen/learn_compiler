# Research: sources/linux/drivers/usb/core/config.c

## Purpose
This file fetches and parses USB configuration and BOS descriptors into kernel host-side descriptor structures. It validates malformed descriptors, applies quirks, builds interface/altsetting/endpoint caches, and releases parsed descriptor memory.

## Important APIs and Data Structures
Important APIs are `usb_get_configuration()`, `usb_destroy_configuration()`, `usb_release_interface_cache()`, `usb_get_bos_descriptor()`, and `usb_release_bos_descriptor()`. Internal parsers handle endpoint descriptors, SuperSpeed/SuperSpeedPlus/eUSB2 endpoint companion descriptors, interface descriptors, interface association descriptors, configurations, and BOS capabilities. Data structures include `struct usb_host_config`, `struct usb_interface_cache`, `struct usb_host_interface`, `struct usb_host_endpoint`, and `struct usb_host_bos`.

## Control Flow
`usb_get_configuration()` reads each device configuration descriptor header, allocates a full raw descriptor buffer, rereads the full descriptor, stores it, and calls `usb_parse_configuration()`. The configuration parser validates descriptor lengths, counts interfaces and alternate settings, records IADs, allocates interface caches, preserves class/vendor extra descriptors, and parses each interface. Interface parsing allocates endpoint arrays and calls `usb_parse_endpoint()` until the next interface. Endpoint parsing validates addresses, duplicates, intervals, max-packet values, quirks, and companion descriptors. BOS parsing reads the BOS header and full capability set, then stores known capability pointers.

## Dependencies
The file depends on USB ch9 descriptors, HCD/core internals from `usb.h`, USB quirk helpers, descriptor I/O through `usb_get_descriptor()`, endian helpers, memory allocation, and device logging.

## Integration Points
Enumeration and reset paths call `usb_get_configuration()` before driver binding. Parsed descriptors populate the data structures consumed by interface creation, endpoint sysfs, usbfs descriptor reads, driver matching, bandwidth scheduling, and user-visible topology dumps. BOS data feeds SuperSpeed capability handling and later policy decisions.

## Risks
The parser is intentionally tolerant of broken devices, so changes can affect real-world compatibility. It mutates invalid intervals, max-packet values, endpoint types, and counts while logging notices. Allocation and cleanup span raw descriptors, config arrays, interface caches, endpoint arrays, strings, and BOS buffers. Duplicate endpoint detection and quirk handling are compatibility-sensitive because rejecting or rewriting descriptors can change which devices enumerate.

## Test and Build Signals
Build signals include successful `usbcore` compilation and clean references to quirk helpers and descriptor constants. Runtime signals include enumeration of devices with multiple configs, altsettings, IADs, SuperSpeed companion descriptors, eUSB2 isochronous companions, BOS capabilities, and graceful notices rather than crashes for malformed descriptors.
