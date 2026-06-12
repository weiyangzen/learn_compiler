# Research: sources/linux/arch/alpha/include/uapi/asm/swab.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `swab.h`.

## Important APIs/Data Structures
- Key callable entry points: `__arch_swab32`.
- Important macros/constants: `_ALPHA_SWAB_H, __arch_swab32`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `__arch_swab32` and the logic expands at compile time.
- Macro definitions such as `_ALPHA_SWAB_H, __arch_swab32` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `linux/types.h`.
- Includes `linux/compiler.h`.
- Includes `asm/compiler.h`.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
