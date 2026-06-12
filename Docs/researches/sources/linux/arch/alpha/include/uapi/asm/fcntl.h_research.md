# Research: sources/linux/arch/alpha/include/uapi/asm/fcntl.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `fcntl.h`.

## Important APIs/Data Structures
- Important macros/constants: `_ALPHA_FCNTL_H, O_CREAT, O_TRUNC, O_EXCL, O_NOCTTY, O_NONBLOCK, O_APPEND, O_DSYNC`.

## Control Flow
- Macro definitions such as `_ALPHA_FCNTL_H, O_CREAT, O_TRUNC, O_EXCL` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm-generic/fcntl.h`.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
