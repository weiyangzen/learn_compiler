# Research: sources/linux/arch/s390/include/uapi/asm/vmcp.h

## Purpose
This header defines the ioctl ABI for the z/VM control-program communication (`vmcp`) interface.

## Important APIs/data structures
It exports three ioctl commands: `VMCP_GETCODE`, `VMCP_SETBUF`, and `VMCP_GETSIZE`. There are no structs in the UAPI surface; the ioctls use integer payloads.

## Control flow
Userspace communicates with the `vmcp` character device by issuing these ioctls to retrieve the last CP response code, set the internal buffer size, or query the current size. The actual command submission path is implemented elsewhere through diagnose code 8 support.

## Dependencies
The file depends on `<linux/ioctl.h>`.

## Integration points
It integrates with z/VM management tools and with the kernel’s VMCP driver, which provides a higher-level char-device interface over s390 CP command execution.

## Risks
The interface is intentionally small and driver-specific. Because it uses raw integer ioctls without inline struct typing, callers must know the driver’s expected sequencing and device semantics from other documentation or implementation files.

## Test/build signals
There are no direct tests. Successful inclusion and correct ioctl behavior against `/dev/vmcp` are the practical validation signals.
