# Research: sources/linux/arch/alpha/include/uapi/asm/fpu.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `fpu.h`.

## Important APIs/Data Structures
- Key callable entry points: `ieee_swcr_to_fpcr, ieee_fpcr_to_swcr`.
- Important macros/constants: `_UAPI__ASM_ALPHA_FPU_H, FPCR_DNOD, FPCR_DNZ, FPCR_INVD, FPCR_DZED, FPCR_OVFD, FPCR_INV, FPCR_DZE`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `ieee_swcr_to_fpcr, ieee_fpcr_to_swcr` and the logic expands at compile time.
- Macro definitions such as `_UAPI__ASM_ALPHA_FPU_H, FPCR_DNOD, FPCR_DNZ, FPCR_INVD` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
