# Research: sources/linux/arch/alpha/include/uapi/asm/posix_types.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `posix_types.h`.

## Important APIs/Data Structures
- Important macros/constants: `_ALPHA_POSIX_TYPES_H, __kernel_ino_t`.

## Control Flow
- Macro definitions such as `_ALPHA_POSIX_TYPES_H, __kernel_ino_t` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm-generic/posix_types.h`.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
