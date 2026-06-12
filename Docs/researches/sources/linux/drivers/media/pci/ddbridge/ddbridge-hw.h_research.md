# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-hw.h

## Purpose
This header declares DDBridge hardware lookup support and the Digital Devices PCI vendor ID.

## Important APIs/Data Structures
It defines `DDVID` as `0xdd01`, declares `struct ddb_device_id` with PCI vendor/device/subvendor/subdevice and a `const struct ddb_info *`, and declares `get_ddb_info()`.

## Control Flow
No executable control flow is present. The header lets the PCI probe layer request board metadata from `ddbridge-hw.c`.

## Dependencies
It includes `ddbridge.h` for `struct ddb_info` and shared type definitions.

## Integration Points
`ddbridge-main.c` includes this header for `DDVID`, PCI ID table macros, and `get_ddb_info()`. `ddbridge-hw.c` implements the declared API.

## Risks
The header is small, but `DDVID` is duplicated into PCI matching logic through macros. An incorrect vendor ID or changed `struct ddb_device_id` layout would break probe matching.

## Test/Build Signals
Compilation of `ddbridge-main.c` and `ddbridge-hw.c` validates the declaration. Runtime confirmation is successful lookup and logging of expected Digital Devices board names.
