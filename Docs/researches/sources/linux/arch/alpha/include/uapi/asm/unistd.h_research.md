# Research: sources/linux/arch/alpha/include/uapi/asm/unistd.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `unistd.h`.

## Important APIs/Data Structures
- Important macros/constants: `_UAPI_ALPHA_UNISTD_H, __NR_umount, __NR_osf_shmat, __NR_getpid, __NR_getuid, __NR_getgid`.

## Control Flow
- Macro definitions such as `_UAPI_ALPHA_UNISTD_H, __NR_umount, __NR_osf_shmat, __NR_getpid` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm/unistd_32.h`.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
