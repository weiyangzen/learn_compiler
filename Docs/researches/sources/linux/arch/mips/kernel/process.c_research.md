# Research: sources/linux/arch/mips/kernel/process.c

## Purpose
This file contains core MIPS task and thread mechanics: thread startup and cloning, stack unwinding, wait-channel lookup, backtrace triggering, stack-top calculation, and per-process floating-point mode switching.

## Important APIs/data structures
- Task lifecycle helpers: `start_thread`, `exit_thread`, `arch_dup_task_struct`, `copy_thread`.
- Stack-analysis structures: `struct mips_frame_info`, `schedule_mfi`.
- Unwinding APIs: `unwind_stack_by_address`, `unwind_stack`, `__get_wchan`.
- FP mode APIs: `mips_get_process_fp_mode`, `mips_set_process_fp_mode`.
- Backtrace helpers: `arch_trigger_cpumask_backtrace`, `raise_backtrace`, `handle_backtrace`.
- Register dump helpers: `mips_dump_regs32`, `mips_dump_regs64`.

## Control flow
For new user threads, `copy_thread()` clones current register state, clears return/error registers, installs the user stack/TLS, and arranges return through `ret_from_fork`; kernel threads instead get a clean frame and return through `ret_from_kernel_thread`. During duplication, `arch_dup_task_struct()` first forces live FPU/MSA/DSP state out of hardware so the copied task state is coherent. For unwind support, `frame_info_init()` analyzes `schedule()` once at boot, then `get_frame_info()` and `unwind_stack_by_address()` decode prologues to recover frame size and saved RA offsets dynamically. FP mode changes update all threads in a process and force cross-CPU rescheduling so no CPU keeps stale FPU mode live.

## Dependencies
The file depends on MIPS thread flags, `pt_regs`, FPU/MSA/DSP helpers, kallsyms for symbol sizing, scheduler APIs, CPU backtrace support, and instruction decoding from `<asm/inst.h>`. Several paths are configuration-sensitive, especially stack protector, microMIPS decoding, MSA, and mixed-width ABI support.

## Integration points
It is a central bridge between generic scheduler/process code and MIPS architectural state. The clone path integrates with fork and kernel-thread creation, the unwind logic feeds stack traces and `get_wchan`, and the FP mode routines support user-facing prctl behavior for o32-on-64-bit environments.

## Risks
This file mixes ABI-sensitive trap-frame setup with instruction-level unwind heuristics. Unwind accuracy depends on recognizing compiler-generated prologues and can degrade if code generation patterns change. FP mode switching is also subtle because it relies on coordinated rescheduling to flush old FPU mode from all CPUs that ran the process.

## Test/build signals
Build signals include successful compilation across microMIPS, MSA, and 32/64-bit combinations. Runtime signals are correct forked thread startup, sensible kernel backtraces and wait-channel reporting, correct randomized/aligned user stack placement, and successful FP mode prctl transitions without stale-register corruption.
