# Research: sources/linux/arch/alpha/include/uapi/asm/sysinfo.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `sysinfo.h`.

## Important APIs/Data Structures
- Important macros/constants: `__ASM_ALPHA_SYSINFO_H, GSI_UACPROC, GSI_IEEE_FP_CONTROL, GSI_IEEE_STATE_AT_SIGNAL, GSI_PROC_TYPE, GSI_GET_HWRPB, SSI_NVPAIRS, SSI_LMF`.

## Control Flow
- Macro definitions such as `__ASM_ALPHA_SYSINFO_H, GSI_UACPROC, GSI_IEEE_FP_CONTROL, GSI_IEEE_STATE_AT_SIGNAL` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
