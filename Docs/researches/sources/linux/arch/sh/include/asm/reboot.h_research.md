# Research: sources/linux/arch/sh/include/asm/reboot.h

## Purpose
Defines SH restart and poweroff entry points used by machine restart code.

## Important APIs/Data Structures
- Primary callable routines include `native_machine_crash_shutdown`.
- Key data structures or typed layouts include `struct machine_ops`.
- Important macros and constants include `__ASM_SH_REBOOT_H`.
- Direct include dependencies visible in the file are `<linux/kdebug.h>`.

## Control Flow
- The file's executable flow is concentrated in `native_machine_crash_shutdown`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<linux/kdebug.h>`.
- Cross-file linkage is visible through extern declarations like `machine_ops`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `native_machine_crash_shutdown`.
- File shape signal: this header is 22 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
