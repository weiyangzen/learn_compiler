# Research: sources/linux/arch/alpha/include/uapi/asm/ioctl.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `ioctl.h`.

## Important APIs/Data Structures
- Important macros/constants: `_ALPHA_IOCTL_H, _IOC_NRBITS, _IOC_TYPEBITS, _IOC_SIZEBITS, _IOC_DIRBITS, _IOC_NRMASK, _IOC_TYPEMASK, _IOC_SIZEMASK`.

## Control Flow
- Macro definitions such as `_ALPHA_IOCTL_H, _IOC_NRBITS, _IOC_TYPEBITS, _IOC_SIZEBITS` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
