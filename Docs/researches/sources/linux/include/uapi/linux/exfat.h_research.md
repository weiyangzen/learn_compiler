# Research: sources/linux/include/uapi/linux/exfat.h

## Purpose
This header exposes exFAT-specific filesystem shutdown control to userspace.

## Important APIs/Data Structures
The only ioctl is `EXFAT_IOC_SHUTDOWN`, using ioctl group `'X'`, command 125, and a `__u32` argument. Shutdown mode flags are `EXFAT_GOING_DOWN_DEFAULT`, `EXFAT_GOING_DOWN_FULLSYNC`, and `EXFAT_GOING_DOWN_NOSYNC`.

## Control Flow
There is no executable control flow. Userspace issues `ioctl(fd, EXFAT_IOC_SHUTDOWN, &flags)` on an exFAT filesystem object; the kernel interprets the supplied mode to decide how much synchronization to perform before forcing shutdown behavior.

## Dependencies
It includes `linux/types.h` and `linux/ioctl.h` for fixed-width argument types and ioctl encoding macros.

## Integration Points
The interface integrates with filesystem test tools, shutdown/fault-injection utilities, and exFAT kernel code. It mirrors the shared shutdown command number also used by generic filesystem and other filesystem-specific UAPIs.

## Risks
The command number overlaps intentionally with other filesystem shutdown ioctls, so callers must target an exFAT fd. Unknown flag values should be rejected by kernel code; userspace should not assume unsupported modes silently degrade.

## Test/Build Signals
Build coverage is UAPI inclusion. Runtime validation requires exFAT-mounted test media and ioctl tests for valid modes, invalid mode rejection, and post-shutdown filesystem behavior.
