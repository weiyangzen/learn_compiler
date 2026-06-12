# Research: sources/linux/arch/m68k/kernel/asm-offsets.c

## Purpose
Generates numeric offsets and constants consumed by m68k assembly sources during the build by emitting `DEFINE()` records for task, thread, register, signal, bootinfo, font, and Amiga hardware layouts.

## Important APIs/Data Structures
- Call surface: `DEFINE`
- Constants/macros: `COMPILE_OFFSETS`, `ASM_OFFSETS_C`

## Control Flow
The single `main()` body is a straight-line sequence of `DEFINE()` invocations guarded by `CONFIG_MMU` and `CONFIG_COLDFIRE`. There is no runtime kernel path; the file is compiled into assembly output and post-processed by kbuild to produce offset headers.

## Dependencies
- Direct includes: `linux/stddef.h`, `linux/sched.h`, `linux/kernel_stat.h`, `linux/kbuild.h`, `asm/bootinfo.h`, `asm/irq.h`, `asm/amigahw.h`, `linux/font.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/uapi/asm/bootinfo.h`

## Integration Points
It integrates with core kernel subsystems through the arch hooks or proc/init/build interfaces declared in this file. Within the listed subset, the most immediate neighbors are `bootinfo.h`.

## Risks
Any field layout drift between C structs and assembly consumers will silently break low-level entry, context-switch, or platform code unless this generator is rebuilt. The conditional `PT_OFF_FORMATVEC` logic is architecture-specific and especially sensitive to trap-frame format differences.

## Test/Build Signals
Primary signal is successful generation of `asm-offsets.h` during the arch build. Breakage normally surfaces as assembly compile failures or runtime corruption in syscall, trap, or interrupt handling.
