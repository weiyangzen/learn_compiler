# Research: sources/linux/arch/m68k/coldfire/entry.S

## Purpose
This assembly file is the main ColdFire exception, interrupt, system-call, and context-switch entry path. It defines the low-level ABI boundary between hardware frames and generic kernel C code.

## Important APIs/Data Structures
- `system_call`: syscall entry that saves registers, dispatches through `sys_call_table`, and handles tracing hooks.
- `ret_from_exception`: common return path that decides between kernel return, user return, reschedule, and signal/notify work.
- `inthandler`: generic interrupt entry that saves state and calls `do_IRQ`.
- `resume`: context-switch helper that swaps kernel/user stack pointers and thread register state.
- Optional `.bss` symbols `sw_ksp` and `sw_usp`: software stack-pointer shadows for `CONFIG_COLDFIRE_SW_A7`.
- Macros such as `SAVE_ALL_SYS`, `SAVE_ALL_INT`, `GET_CURRENT`, and `RESTORE_USER`: imported from arch headers and central to frame layout.

## Control Flow
`system_call` saves user state, re-enables interrupts, validates the syscall number, resolves the function pointer, and either invokes it directly or goes through `syscall_trace_enter`/`syscall_trace_leave` when tracing is active. Both syscalls and hardware interrupts eventually funnel into `ret_from_exception`. That routine disables interrupts, distinguishes kernel versus user return by inspecting the saved status register, optionally performs preemption, checks `TIF_NEED_RESCHED`, and calls `do_notify_resume` before restoring user context. `inthandler` is simpler: it saves the interrupt frame, derives the vector number from `PT_OFF_FORMATVEC`, and calls `do_IRQ`.

## Dependencies
This file depends on the exact `pt_regs`, `thread_info`, and task-thread offsets from generated assembler headers, on C helpers such as `do_IRQ`, `preempt_schedule_irq`, `syscall_trace_enter`, and `do_notify_resume`, and on ColdFire frame semantics.

## Integration Points
It is the first-level handler for almost all runtime CPU transitions once `vectors.c` installs `system_call` and `inthandler` into the vector table. Scheduler context switching also depends on `resume`.

## Risks
This code is extremely sensitive to structure offsets, calling conventions, and interrupt state. Any mismatch with generated offsets or thread flag definitions breaks control flow catastrophically. The syscall tracing path also depends on carefully maintaining dummy return slots and saved switch-stack layout.

## Test/Build Signals
- Built as a core ColdFire object and linked into every ColdFire kernel.
- Runtime validation is broad: successful syscalls, interrupts, signal delivery, and context switches all depend on it.
- There are no tests in the file; regressions usually surface as boot failures, bad exceptions, or corrupted returns to userspace.
