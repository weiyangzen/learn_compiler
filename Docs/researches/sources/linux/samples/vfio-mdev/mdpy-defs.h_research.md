# Research: sources/linux/samples/vfio-mdev/mdpy-defs.h

## Purpose
Define the virtual PCI identity and configuration offsets for the mdpy mediated display device.

## Important APIs/Data Structures
Defines vendor/device/subvendor/subdevice IDs and vendor capability offsets for format, width, and height fields.

## Control Flow
No executable control flow; this header supplies constants.

## Dependencies
Depends on PCI ID constants from included contexts and DRM fourcc users interpreting the format field.

## Integration Points
Used by `mdpy-fb.c` to identify the virtual PCI display and read framebuffer configuration from PCI config space.

## Risks
Constants must match the mdpy device implementation; mismatches prevent driver binding or correct mode setup.

## Test/Build Signals
Compile success and correct `mdpy-fb` probe reads validate the definitions.
