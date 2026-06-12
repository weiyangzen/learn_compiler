# Research: sources/linux/include/linux/btrfs.h

## Purpose
Provides the kernel include wrapper for Btrfs UAPI definitions.

## Important APIs/Data Structures
This file declares no kernel-local structures or functions. It includes `uapi/linux/btrfs.h`, making userspace-visible Btrfs constants and ioctl structures available to in-kernel code that includes the Linux wrapper path.

## Control Flow
There is no control flow.

## Dependencies
The only dependency is `uapi/linux/btrfs.h`.

## Integration Points
Used where kernel code wants the standard Linux include path for Btrfs UAPI declarations.

## Risks
Because it is only a wrapper, all semantic risk is in the UAPI header it exposes. Consumers should not assume additional kernel-only helpers are provided here.

## Test/Build Signals
Successful compilation confirms the UAPI header is reachable and guarded. There is no runtime behavior to test in this file.
