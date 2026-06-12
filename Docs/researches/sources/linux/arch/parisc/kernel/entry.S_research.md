# Research: sources/linux/arch/parisc/kernel/entry.S

## Purpose
Implements the PA-RISC low-level exception vectors, interrupt/syscall return paths, context switching, and ftrace entry trampolines.

## Important APIs/Data Structures
Important entry labels include `fault_vector_20`, `fault_vector_11`, `ret_from_kernel_thread`, `_switch_to`, `_switch_to_ret`, `syscall_exit_rfi`, `intr_return`, `intr_save`, `sys_\name\(`, `child_return` and supporting macros/constants such as `NUM_PIPELINE_INSNS`, `NUM_PIPELINE_INSNS`, `FTRACE_FRAME_SIZE`, `FTRACE_FRAME_SIZE`.

## Control Flow
The file begins with architected fault vector tables, then funnels traps and interrupts through save paths that construct `pt_regs`, switches between scheduler and return paths depending on thread flags, restores user state differently for normal syscall exits versus traced or signal-modified returns, and finally exposes dedicated assembly trampolines for ftrace, graph tracing, and call-on-stack helpers.

## Dependencies
Direct dependencies visible in the file include `asm/asm-offsets.h`, `asm/psw.h`, `asm/cache.h`, `asm/assembly.h`, `asm/signal.h`, `asm/unistd.h`, `asm/ldcw.h`, `asm/traps.h`, `asm/thread_info.h`, `asm/alternative.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
It is the central integration point between the hardware exception model and higher-level PA-RISC C code such as `handle_interruption`, `do_cpu_irq_mask`, scheduler entry points, signal handling, and the tracing infrastructure.

## Risks
This file owns register save/restore correctness, privilege transitions, and return-path integrity. Any regression can break interrupts, syscalls, signals, ptrace, or tracing globally, often in ways that make postmortem debugging difficult.

## Test/Build Signals
Build signals are successful assembly plus correct consumption of generated offsets. Runtime confidence comes from booting, taking interrupts and faults, handling signals, tracing function entry/exit, and executing syscalls without register corruption.
