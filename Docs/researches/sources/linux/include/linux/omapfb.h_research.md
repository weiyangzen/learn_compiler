# Research: sources/linux/include/linux/omapfb.h

## Purpose
Provides the kernel include wrapper for OMAP framebuffer UAPI definitions.

## Important APIs/data structures
The header primarily includes `<uapi/linux/omapfb.h>`, making OMAP framebuffer ioctl/data definitions visible to in-kernel users.

## Control flow
There is no local control flow; consumers include this header to share UAPI structures and constants with OMAP framebuffer implementation code.

## Dependencies
Depends on the UAPI OMAP framebuffer header.

## Integration points
Integrates kernel OMAP framebuffer driver code with the userspace-visible ABI definitions.

## Risks
Because it exposes UAPI-defined layouts, changes must preserve userspace ABI compatibility in the included header.

## Test/build signals
Build signals are OMAP framebuffer code compiling against the UAPI include. Runtime signals are ioctl compatibility between userspace and the framebuffer driver.
