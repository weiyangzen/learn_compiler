# Research: sources/linux/include/linux/sonypi.h

## Purpose
This header contains internal command constants for communication between the Sony Programmable I/O VAIO driver and video-related camera control code.

## Important APIs/data structures
It defines `SONYPI_COMMAND_*` numeric constants for camera operations such as setting camera enablement, brightness, contrast, hue, color, sharpness, picture, and AGC. Several get commands are marked obsolete. It includes `uapi/linux/sonypi.h` for the public ABI.

## Control flow
There are no functions. Callers pass one of the command IDs through the driver-specific communication path, and the Sony PI implementation interprets the command number.

## Dependencies
The only direct dependency is the Sony PI UAPI header.

## Integration points
The comments identify the integration point as communication between V4L code and `sonypi`.

## Risks
The interface is legacy and contains obsolete command IDs that should not be treated as fully supported capabilities. Numeric values are fixed contracts; changing them would break callers.

## Test/build signals
Build signals are consumers compiling against the constants. Runtime signals would be successful camera-control command handling on supported VAIO hardware.
