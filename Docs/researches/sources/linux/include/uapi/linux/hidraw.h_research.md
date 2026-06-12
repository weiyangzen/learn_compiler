# Research: sources/linux/include/uapi/linux/hidraw.h

## Purpose
This header defines the `hidraw` character-device ABI for direct HID report access. It exposes report descriptor queries, raw device identity, feature/input/output report ioctls, and hidraw minor/device limits.

## Important APIs and Data Structures
`struct hidraw_report_descriptor` stores descriptor size and bytes. `struct hidraw_devinfo` returns bus type, vendor, and product IDs. Ioctls include `HIDIOCGRDESCSIZE`, `HIDIOCGRDESC`, `HIDIOCGRAWINFO`, name/physical/unique string queries, feature/input/output get/set operations, and `HIDIOCREVOKE`.

## Control Flow
User space opens a hidraw node, queries descriptor size and content, optionally identifies the device, then reads/writes reports directly or uses typed report ioctls. Revocation invalidates future access through the descriptor.

## Dependencies
It includes `<linux/hid.h>` for HID constants and `<linux/types.h>` for UAPI types.

## Integration Points
The header integrates with the HID raw driver and applications that implement their own HID report parsing instead of using hiddev's parsed model.

## Risks
Hidraw exposes raw device protocol, so user space must know report IDs, lengths, and direction. Descriptor-size limits and ioctl lengths must be respected, and revoked devices must be handled cleanly.

## Test and Build Signals
Build signals include hidraw utility compilation. Runtime signals include descriptor retrieval, correct vendor/product reporting, successful feature/input/output report transactions, and appropriate errors after revocation or unplug.
