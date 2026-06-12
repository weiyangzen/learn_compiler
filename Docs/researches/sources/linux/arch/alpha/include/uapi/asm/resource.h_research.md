# Research: sources/linux/arch/alpha/include/uapi/asm/resource.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `resource.h`.

## Important APIs/Data Structures
- Important macros/constants: `_ALPHA_RESOURCE_H, RLIMIT_NOFILE, RLIMIT_AS, RLIMIT_NPROC, RLIMIT_MEMLOCK, RLIM_INFINITY`.

## Control Flow
- Macro definitions such as `_ALPHA_RESOURCE_H, RLIMIT_NOFILE, RLIMIT_AS, RLIMIT_NPROC` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm-generic/resource.h`.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
