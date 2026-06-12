# Research: sources/linux/arch/alpha/include/uapi/asm/termios.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `termios.h`.

## Important APIs/Data Structures
- Important data structures: `sgttyb, tchars, ltchars, winsize, termio`.
- Important macros/constants: `_UAPI_ALPHA_TERMIOS_H, NCC, _VINTR, _VQUIT, _VERASE, _VKILL, _VEOF, _VMIN`.

## Control Flow
- Macro definitions such as `_UAPI_ALPHA_TERMIOS_H, NCC, _VINTR, _VQUIT` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm/ioctls.h`.
- Includes `asm/termbits.h`.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
