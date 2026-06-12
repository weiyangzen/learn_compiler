# Research: sources/linux/include/uapi/linux/kernel.h

## Purpose
`kernel.h` is a tiny UAPI compatibility header that exposes the kernel sysinfo structure to user space by including the architecture-specific sysinfo definition.

## Important APIs/Data Structures
The header itself declares no structures or macros beyond the include guard. Its effective API is the `struct sysinfo` and related definitions provided by `<linux/sysinfo.h>`.

## Control Flow
User-space code includes this header when it expects kernel-style system information declarations, then calls interfaces such as `sysinfo()` through libc or syscall wrappers.

## Dependencies
The only direct dependency is `<linux/sysinfo.h>`.

## Integration Points
It integrates with legacy user-space code that included `<linux/kernel.h>` for sysinfo declarations rather than including `<linux/sysinfo.h>` directly.

## Risks
Because it is only an include shim, adding assumptions about broader kernel helpers would be incorrect. Consumers should include the more specific header when possible.

## Test/Build Signals
Build tests should verify legacy code including this header still sees `struct sysinfo`. Runtime tests belong to the `sysinfo()` syscall or libc wrapper, not this header itself.
