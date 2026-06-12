# Research: sources/linux/arch/alpha/include/uapi/asm/auxvec.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `auxvec.h`.

## Important APIs/Data Structures
- Important macros/constants: `__ASM_ALPHA_AUXVEC_H, AT_SYSINFO, AT_SYSINFO_EHDR, AT_L1I_CACHESHAPE, AT_L1D_CACHESHAPE, AT_L2_CACHESHAPE, AT_L3_CACHESHAPE, AT_VECTOR_SIZE_ARCH`.

## Control Flow
- Macro definitions such as `__ASM_ALPHA_AUXVEC_H, AT_SYSINFO, AT_SYSINFO_EHDR, AT_L1I_CACHESHAPE` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
