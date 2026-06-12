# Research: sources/linux/arch/alpha/include/uapi/asm/console.h

## Purpose
Exports Alpha-specific userspace ABI constants, layouts, or aliases from `console.h`.

## Important APIs/Data Structures
- Important macros/constants: `_UAPI__AXP_CONSOLE_H, CCB_GETC, CCB_PUTS, CCB_RESET_TERM, CCB_SET_TERM_INT, CCB_SET_TERM_CTL, CCB_PROCESS_KEYCODE, CCB_OPEN_CONSOLE`.

## Control Flow
- Macro definitions such as `_UAPI__AXP_CONSOLE_H, CCB_GETC, CCB_PUTS, CCB_RESET_TERM` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through libc, syscall wrappers, debuggers, and any userspace tool that consumes Alpha ABI headers during build.

## Risks
- Userspace-visible constants and struct layouts are ABI contracts; incompatible edits would break compiled programs or tools.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
- ABI headers are also exercised when userspace or compat tooling builds against exported Alpha headers.
