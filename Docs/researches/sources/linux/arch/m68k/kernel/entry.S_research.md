# Research: sources/linux/arch/m68k/kernel/entry.S

## Purpose
Implements the m68k low-level exception, syscall, interrupt, signal-return, and context-switch entry paths, including scheduler handoff and FPU state save/restore for MMU non-ColdFire systems.

## Important APIs/Data Structures
- Call surface: `__sys_fork`, `__sys_clone`, `__sys_vfork`, `__sys_clone3`, `sys_sigreturn`, `sys_rt_sigreturn`, `buserr`, `trap`, `ret_from_fork`, `ret_from_kernel_thread`
- Global assembly symbols: `system_call`, `buserr`, `trap`, `resume`, `sys_call_table`, `__sys_fork`, `__sys_clone`, `__sys_vfork`, `bad_interrupt`, `auto_irqhandler_fixup`

## Control Flow
Top-level `ENTRY()` labels handle fork helpers, signal returns, bus errors, traps, syscall entry/exit, autovector and user interrupts, bad interrupts, and the `resume` context switch path. The file saves register frames, consults `thread_info` flags for tracing/seccomp/reschedule/signal work, dispatches through `sys_call_table` or `do_IRQ`, and restores user or kernel context on exit.

## Dependencies
- Direct includes: `linux/linkage.h`, `asm/errno.h`, `asm/setup.h`, `asm/traps.h`, `asm/unistd.h`, `asm/asm-offsets.h`, `asm/entry.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/setup.h`, `sources/linux/arch/m68k/include/uapi/asm/setup.h`, `sources/linux/arch/m68k/include/asm/traps.h`, `sources/linux/arch/m68k/include/asm/unistd.h`, `sources/linux/arch/m68k/include/uapi/asm/unistd.h`
- External linkage points referenced or exported here include `system_call`, `buserr`, `trap`, `resume`, `sys_call_table`, `__sys_fork`, `__sys_clone`, `__sys_vfork`.

## Integration Points
It sits on the critical boundary between CPU exceptions and higher-level C handlers such as scheduler, signal, tracing, seccomp, and IRQ code. Within the listed subset, the most immediate neighbors are `setup.h`, `setup.h`, `traps.h`, `unistd.h`, `unistd.h`.

## Risks
This file is extremely sensitive to stack-frame layout, `asm-offsets.h` values, and configuration guards such as `CONFIG_MMU`, `CONFIG_COLDFIRE`, and FPU emulation options. Small mistakes here produce crashes, privilege transitions with wrong SR bits, or silent register corruption.

## Test/Build Signals
Build signals include successful assembly against generated offsets and linked syscall/IRQ symbols. Runtime confidence comes from boot stability, syscall correctness, signal delivery, tracing/seccomp behavior, interrupt handling, and context-switch/FPU stress on the supported CPU variants.
