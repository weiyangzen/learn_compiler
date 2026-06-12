# Research: sources/linux/arch/alpha/include/uapi/asm/socket.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `socket.h`.

## Important APIs/Data Structures
- Important macros/constants: `_UAPI_ASM_SOCKET_H, SOL_SOCKET, SO_DEBUG, SO_REUSEADDR, SO_KEEPALIVE, SO_DONTROUTE, SO_BROADCAST, SO_LINGER`.

## Control Flow
- Macro definitions such as `_UAPI_ASM_SOCKET_H, SOL_SOCKET, SO_DEBUG, SO_REUSEADDR` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `linux/posix_types.h`.
- Includes `asm/sockios.h`.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
