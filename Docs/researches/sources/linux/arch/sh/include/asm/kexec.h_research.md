# Research: sources/linux/arch/sh/include/asm/kexec.h

## Purpose
Publishes SH kexec relocation, purgatory, and crash-shutdown entry points needed by reboot-to-kernel flows.

## Important APIs/Data Structures
- Primary callable routines include `reserve_crashkernel`, `crash_setup_regs`.
- Important macros and constants include `__ASM_SH_KEXEC_H`, `KEXEC_SOURCE_MEMORY_LIMIT`, `KEXEC_DESTINATION_MEMORY_LIMIT`, `KEXEC_CONTROL_MEMORY_LIMIT`, `KEXEC_CONTROL_PAGE_SIZE`, `KEXEC_ARCH`.
- Direct include dependencies visible in the file are `<asm/ptrace.h>`, `<asm/string.h>`, `<linux/kernel.h>`.

## Control Flow
- The file's executable flow is concentrated in `reserve_crashkernel`, `crash_setup_regs`, which are the main entry points other SH code reaches.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- Direct include dependencies are `<asm/ptrace.h>`, `<asm/string.h>`, `<linux/kernel.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_KEXEC_CORE`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `reserve_crashkernel`, `crash_setup_regs`.
- File shape signal: this header is 72 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
