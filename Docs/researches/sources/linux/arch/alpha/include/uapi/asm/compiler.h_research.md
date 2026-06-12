# Research: sources/linux/arch/alpha/include/uapi/asm/compiler.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `compiler.h`.

## Important APIs/Data Structures
- Important macros/constants: `_UAPI__ALPHA_COMPILER_H, __kernel_ldbu, __kernel_ldwu, __kernel_stb, __kernel_stw`.

## Control Flow
- Macro definitions such as `_UAPI__ALPHA_COMPILER_H, __kernel_ldbu, __kernel_ldwu, __kernel_stb` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Heavy inline assembly or PALcode coupling makes behavior sensitive to compiler constraints, calling conventions, and emulator/firmware differences.
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
