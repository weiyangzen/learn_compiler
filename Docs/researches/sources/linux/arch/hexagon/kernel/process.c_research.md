# Research: sources/linux/arch/hexagon/kernel/process.c

## Purpose
This file provides Hexagon task and thread lifecycle support: starting new user threads, creating kernel or user clones, idling the CPU, clearing thread state, unwinding blocked tasks, and returning pending work before re-entering user mode. It is the architecture half of core scheduler and fork integration.

## Important APIs/Data Structures
Important entry points are `start_thread()`, `arch_cpu_idle()`, `copy_thread()`, `flush_thread()`, `__get_wchan()`, and `do_work_pending()`. The implementation manipulates `struct pt_regs`, `struct thread_info`, and `struct hexagon_switch_stack`, and it uses the saved-register layout emitted by `asm-offsets.c`.

## Control Flow
`copy_thread()` builds the child’s initial kernel stack by placing `pt_regs` and switch-stack state at the top of `THREAD_SIZE`, then sets up return points so the child enters either fork return or a kernel thread trampoline. `do_work_pending()` is the user-return gate: it checks thread flags, delivers signals or reschedules as needed, and only then allows register restore to continue.

## Dependencies
The file depends on scheduler, task-stack, tick, slab, uaccess, and resume-to-user-mode helpers from generic kernel code. Architecture-specific behavior comes from `registers.h`, thread-info layout, and low-level return paths in assembly.

## Integration Points
It integrates with `vm_entry.S` through the `ret_from_fork` path and with `signal.c` because pending signal work is handled on the path back to user mode. `stacktrace.c` and `traps.c` also depend on its stack-frame conventions when unwinding.

## Risks
Thread-stack layout bugs are especially dangerous because they can corrupt the first return from fork or make unwinding impossible. `do_work_pending()` is also easy to get wrong because it must preserve syscall restart, signal, and reschedule semantics while running in a partially restored context.

## Test/Build Signals
Build signals are straightforward because `process.o` is always included. Runtime validation includes successful `fork()` and kernel thread creation, correct reschedule and signal behavior on user return, and sane blocked-task stack traces.
