# Research: sources/linux/arch/alpha/include/uapi/asm/reg.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `reg.h`.

## Important APIs/Data Structures
- Important macros/constants: `__reg_h__, EF_V0, EF_T0, EF_T1, EF_T2, EF_T3, EF_T4, EF_T5`.

## Control Flow
- Macro definitions such as `__reg_h__, EF_V0, EF_T0, EF_T1` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
