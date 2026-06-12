# Research: sources/linux/arch/alpha/include/uapi/asm/gentrap.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `gentrap.h`.

## Important APIs/Data Structures
- Important macros/constants: `_ASMAXP_GENTRAP_H, GEN_INTOVF, GEN_INTDIV, GEN_FLTOVF, GEN_FLTDIV, GEN_FLTUND, GEN_FLTINV, GEN_FLTINE`.

## Control Flow
- Macro definitions such as `_ASMAXP_GENTRAP_H, GEN_INTOVF, GEN_INTDIV, GEN_FLTOVF` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
