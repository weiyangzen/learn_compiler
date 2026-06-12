# Research: sources/linux/include/linux/videodev2.h

## Purpose
Acts as the kernel include wrapper for Video4Linux2 definitions. It prepares kernel-only prerequisites and then includes the uapi V4L2 header.

## Important APIs/Data Structures
This header contributes no local V4L2 structures beyond the include wrapper. It exposes the UAPI definitions from `uapi/linux/videodev2.h` after including kernel time and kernel utility headers needed by those declarations.

## Control Flow
There is no runtime control flow. Kernel code includes this wrapper to obtain V4L2 ioctl, buffer, format, control, and capability definitions from the UAPI header.

## Dependencies
Includes `linux/time.h`, `linux/kernel.h`, and `uapi/linux/videodev2.h`. It depends on the UAPI header for the actual ABI contract.

## Integration Points
Used by V4L2 drivers, media subsystem code, and helper libraries inside the kernel that need the V4L2 ABI definitions.

## Risks
Wrapper include ordering matters for types referenced by the UAPI header. Changes to the UAPI header affect userspace ABI and driver expectations; this file should remain a thin bridge.

## Test/Build Signals
Build validation is V4L2/media driver compilation. Runtime behavior is tested through V4L2 ioctl and streaming tests, while this wrapper itself has no direct runtime behavior.
