# Research: sources/linux/arch/x86/kernel/ptrace.c

## Purpose
This file implements x86 ptrace register access and regset export. It covers native and compat register layouts, debug-register virtualization, hardware-breakpoint plumbing, I/O-permission bitmap exposure, and the x86 regset view used by core dumps and `PTRACE_GETREGSET`.

## Important APIs/Data Structures
Key public entry points are `regs_query_register_offset()`, `regs_query_register_name()`, `arch_ptrace()`, `compat_arch_ptrace()`, `ptrace_disable()`, `update_regset_xstate_info()`, `task_user_regset_view()`, `send_sigtrap()`, and `user_single_step_report()`. Important internal structures include `regoffset_table`, `x86_32_regsets`, `x86_64_regsets`, and the perf-backed breakpoint state in `thread->ptrace_bps`.

## Control Flow
The file first defines architecture-specific `getreg()`/`putreg()` handling, including segment-register validation and TF masking through `TIF_FORCED_TF`. `arch_ptrace()` then maps classic ptrace requests onto raw register access or regset copying. Debug-register writes are translated into perf hardware breakpoints: DR0-DR3 carry addresses, DR6/DR7 are virtualized, and `ptrace_write_dr7()` rebuilds breakpoint attributes with rollback on failure. Compat handlers translate 32-bit user layouts on 64-bit kernels.

## Dependencies
It depends on ptrace core, perf/hw_breakpoint, FPU regset helpers, xstate sizing, compat support, segment/base helpers from `process_64.c`, and I/O bitmap management.

## Integration Points
Debuggers, crash dump generation, seccomp/single-step reporting, and userspace register-inspection tools all reach this file. The regset arrays are also how ELF core dumps decide what x86 register notes to emit.

## Risks
The file carries ABI debt. Its own comments call out that `PTRACE_GETREGSET`/`SETREGSET` are effectively format-ambiguous because the regset view depends on the task’s current mode. Debug-register virtualization must also stay in sync with perf breakpoint semantics or ptrace will expose impossible DR state.

## Test/Build Signals
Build behavior varies by native/compat config, xstate size, and shadow-stack support. Practical validation comes from working debuggers, correct core dumps, and reliable hardware breakpoint behavior across native, IA32, and x32 tasks.
