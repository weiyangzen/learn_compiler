# Research: sources/linux/arch/alpha/include/uapi/asm/mman.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `mman.h`.

## Important APIs/Data Structures
- Important macros/constants: `__ALPHA_MMAN_H__, PROT_READ, PROT_WRITE, PROT_EXEC, PROT_SEM, PROT_NONE, PROT_GROWSDOWN, PROT_GROWSUP`.

## Control Flow
- Macro definitions such as `__ALPHA_MMAN_H__, PROT_READ, PROT_WRITE, PROT_EXEC` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
