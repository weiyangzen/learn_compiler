# Research: sources/linux/include/uapi/linux/ccs.h

## Purpose
This small UAPI header defines ioctl commands for CCS character devices, likely exposing control operations for availability and firmware update state.

## Important APIs/data structures
The ioctl type is `'o'`. `CCS_IOCTL_GET_AVAILABLE` is an `_IOR` command returning an `int`, and `CCS_IOCTL_GET_FLASH` is another `_IOR` command returning an `int`. No custom structs are defined.

## Control flow
User space calls the ioctl on a CCS device and receives integer state values. The driver owns the interpretation of availability and flash-related state.

## Dependencies
It includes `linux/ioctl.h` for `_IOR`.

## Integration points
The header integrates with user-space management or diagnostic code that targets the matching CCS driver. Because it exposes only ioctl numbers, most semantic details are in the driver implementation outside this file.

## Risks
The names are generic and the return integer meanings are not documented here, so callers must rely on driver documentation or source. ABI stability depends on preserving ioctl numbers and payload type.

## Test/build signals
Build checks include simple inclusion and ioctl macro expansion. Runtime tests require the matching CCS device and should verify both ioctls return expected integer values and fail cleanly on unsupported devices.
