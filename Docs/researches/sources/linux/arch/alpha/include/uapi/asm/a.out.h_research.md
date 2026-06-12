# Research: sources/linux/arch/alpha/include/uapi/asm/a.out.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `a.out.h`.

## Important APIs/Data Structures
- Important data structures: `filehdr, aouthdr, scnhdr, exec`.
- Important macros/constants: `_UAPI__ALPHA_A_OUT_H__, a_info, a_text, a_data, a_bss, a_entry, a_textstart, a_datastart`.

## Control Flow
- Macro definitions such as `_UAPI__ALPHA_A_OUT_H__, a_info, a_text, a_data` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `linux/types.h`.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
