# Research: sources/linux/arch/sh/include/asm/vmlinux.lds.h

## Purpose
Provides SH linker-script fragments used when assembling the final kernel image layout.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_SH_VMLINUX_LDS_H`, `DWARF_EH_FRAME`.
- Direct include dependencies visible in the file are `<asm-generic/vmlinux.lds.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<asm-generic/vmlinux.lds.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_DWARF_UNWINDER`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve exported constants such as `__ASM_SH_VMLINUX_LDS_H`, `DWARF_EH_FRAME` without falling back to generic definitions.
- File shape signal: this header is 18 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
