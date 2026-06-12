# Research: sources/linux/include/linux/cciss_ioctl.h

## Purpose
Wraps CCISS UAPI ioctl definitions and declares 32-bit compatibility ioctl structures when compat support is enabled.

## Important APIs/Data Structures
Includes `uapi/linux/cciss_ioctl.h`. Under `CONFIG_COMPAT`, defines `IOCTL32_Command_struct`, `BIG_IOCTL32_Command_struct`, and ioctl numbers `CCISS_PASSTHRU32` and `CCISS_BIG_PASSTHRU32` with 32-bit user pointers.

## Control Flow
There is no runtime control flow in the header. Compat ioctl dispatch code can use the 32-bit structures to translate user requests.

## Dependencies
Depends on the CCISS UAPI header and compat configuration.

## Integration Points
Used by legacy Compaq/HP Smart Array CCISS driver ioctl handling, especially 32-bit userspace on 64-bit kernels.

## Risks
Pointer truncation and structure layout must match 32-bit userspace ABI. Incorrect compat translation can corrupt passthrough commands.

## Test/Build Signals
Build with `CONFIG_COMPAT` validates structure definitions. Runtime tests should issue passthrough ioctls from 32-bit userspace where supported.
