# Research: sources/linux/include/uapi/linux/major.h

## Purpose
This header exports historic Linux character and block device major numbers for userspace and kernel UAPI consumers.

## Important APIs/data structures
- Macros assign major numbers to memory, ramdisk, floppy, TTY, lp, loop, SCSI, IDE, misc, sound, framebuffer, MTD, netlink, NBD, USB, MMC, Xen, MSR, CPUID, block extended majors, and many legacy devices.
- Some aliases intentionally share values, reflecting block/char namespaces, architecture-specific uses, or historical compatibility.

## Control flow
There is no runtime control flow. Device-management code can compare or construct device numbers using these major assignments.

## Dependencies
The header is standalone behind its include guard.

## Integration points
It integrates with device node creation, static `/dev` compatibility, udev-style tooling, filesystem images that pre-create nodes, and legacy drivers.

## Risks
The list encodes historical allocations and collisions across contexts. New code should prefer dynamic discovery where possible, because static major assumptions may not describe all modern devices. Numeric changes would break existing device nodes and scripts.

## Test/build signals
Signals include UAPI compile checks, device-number regression tests, and static device-node tests in initramfs or compatibility images.
