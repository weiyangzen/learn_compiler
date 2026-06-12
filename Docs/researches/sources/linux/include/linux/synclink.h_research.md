# Research: sources/linux/include/linux/synclink.h

## Purpose
This header supplements the SyncLink multiprotocol serial adapter UAPI with 32-bit ioctl compatibility definitions for 64-bit kernels.

## Important APIs/Data Structures
It includes `uapi/linux/synclink.h`. Under `CONFIG_COMPAT`, it defines `struct MGSL_PARAMS32` with compat-sized fields and ioctl numbers `MGSL_IOCSPARAMS32` and `MGSL_IOCGPARAMS32`.

## Control Flow
On compat-enabled kernels, ioctl handling can recognize the 32-bit parameter layout and translate it to the native SyncLink configuration representation. Without compat support, this header only re-exports the UAPI definitions.

## Dependencies
The header depends on `uapi/linux/synclink.h`, and conditionally on `linux/compat.h` for `compat_ulong_t`.

## Integration Points
It integrates SyncLink character-device ioctl handling with 32-bit userspace processes running on 64-bit kernels.

## Risks
The compat structure must match the 32-bit userspace ABI exactly. Any mismatch in field width or ioctl number breaks configuration ioctls for compat applications.

## Test/Build Signals
Build signals include SyncLink driver compilation with and without `CONFIG_COMPAT`. Runtime signals include successful 32-bit ioctl set/get parameter operations and parity with native ioctl behavior.
