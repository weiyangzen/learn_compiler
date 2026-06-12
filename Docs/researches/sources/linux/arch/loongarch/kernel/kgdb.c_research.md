# Research: sources/linux/arch/loongarch/kernel/kgdb.c

## Purpose
Implements the LoongArch KGDB backend: register marshalling, single-step/breakpoint handling, and notifier integration with exceptions and hardware breakpoints.

## Important APIs/Data Structures
Key types: `dbg_reg_def_t`, `pt_regs`, `task_struct`, `notifier_block`, `die_args`, `loongarch_instruction`, `hw_breakpoint`, `perf_event`. Key entry points: `save_fp`, `restore_fp`, `STACK_FRAME_NON_STANDARD`, `kgdb_nmicallback`, `dbg_get_reg`, `flush_icache_range`, `atomic_set`, `undo_single_step`, `kgdb_arch_update_addr`, `for_each_online_cpu`.

## Control Flow
Main functions in this unit include `save_fp`, `restore_fp`, `STACK_FRAME_NON_STANDARD`, `kgdb_nmicallback`, `dbg_get_reg`, `flush_icache_range`, `atomic_set`, `undo_single_step`, `kgdb_arch_update_addr`, `for_each_online_cpu`. The backend translates between `pt_regs`/thread state and GDB register packets, manages software and hardware breakpoints, emulates single-step by patching instructions when necessary, and participates in die-notifier based exception handling.

## Dependencies
Direct dependencies visible in this file include `linux/hw_breakpoint.h`, `linux/kdebug.h`, `linux/kgdb.h`, `linux/objtool.h`, `linux/processor.h`, `linux/ptrace.h`, `linux/sched.h`, `linux/smp.h`, `asm/cacheflush.h`, `asm/fpu.h`.

## Integration Points
It forms part of the debugger/syscall/signal ABI seam, so ptrace, audit, seccomp, signal delivery, and low-level debuggers depend on it.

## Risks
Debug-state ownership is subtle across CPUs and tasks; slot leaks or wrong register programming can destabilize exception handling or misattribute events.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks. Debugger/perf smoke tests are important because register marshalling and exception ownership bugs rarely show up in compile-only coverage.
