# Research: sources/linux/arch/alpha/include/uapi/asm/termbits.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `termbits.h`.

## Important APIs/Data Structures
- Important data structures: `termios, termios2, ktermios`.
- Important macros/constants: `_ALPHA_TERMBITS_H, NCCS, VEOF, VEOL, VEOL2, VERASE, VWERASE, VKILL`.

## Control Flow
- Macro definitions such as `_ALPHA_TERMBITS_H, NCCS, VEOF, VEOL` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm-generic/termbits-common.h`.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
