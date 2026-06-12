# Research: sources/linux/arch/alpha/include/uapi/asm/bitsperlong.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `bitsperlong.h`.

## Important APIs/Data Structures
- Important macros/constants: `__ASM_ALPHA_BITSPERLONG_H, __BITS_PER_LONG`.

## Control Flow
- Macro definitions such as `__ASM_ALPHA_BITSPERLONG_H, __BITS_PER_LONG` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm-generic/bitsperlong.h`.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
