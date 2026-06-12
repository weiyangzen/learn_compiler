# Research: sources/linux/include/linux/fd.h

## Purpose
This header wraps floppy disk uapi definitions and provides a 32-bit compatibility ioctl encoding.

## Important APIs/Data Structures
`struct compat_floppy_struct` mirrors floppy geometry and layout fields with compat-sized members. `FDGETPRM32` encodes the compat ioctl for retrieving floppy parameters.

## Control Flow
There is no direct control flow. Floppy ioctl handlers can select native or compat parameter structures based on the syscall ABI.

## Dependencies
It includes `uapi/linux/fd.h` and `linux/compat.h`.

## Integration Points
The integration point is floppy block driver ioctl handling, especially compat tasks calling legacy floppy ioctls.

## Risks
The layout is ABI-sensitive. Any mismatch in field sizes or ioctl encoding can corrupt userspace data exchange for 32-bit processes.

## Test/Build Signals
Build signals are floppy driver and compat ioctl compilation. Runtime signals are native and 32-bit compat `FDGETPRM` ioctl tests.
