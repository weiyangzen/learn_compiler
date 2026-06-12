# Research: sources/linux/include/uapi/linux/usb/cdc-wdm.h

## Purpose
This header defines the userspace ioctl for USB CDC WDM management devices to query maximum command size.

## Important APIs/Data Structures
`IOCTL_WDM_MAX_COMMAND` is an `_IOR('H', 0xA0, __u16)` ioctl that returns the maximum command length supported by the WDM device.

## Control Flow
Userspace opens the CDC WDM character device and issues the ioctl to size command buffers before read/write protocol exchanges.

## Dependencies
It relies on ioctl macros and `__u16` from the included UAPI environment.

## Integration Points
It is used by modem and management protocol daemons that communicate over CDC WDM endpoints.

## Risks
The returned command size is a device/driver contract. Callers that ignore it may truncate commands or submit oversized buffers.

## Test/Build Signals
Build signals include ioctl constant visibility. Runtime signals include a successful ioctl returning a sane nonzero maximum on a CDC WDM device.
