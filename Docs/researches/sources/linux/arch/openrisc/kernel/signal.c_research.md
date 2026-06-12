# Research: sources/linux/arch/openrisc/kernel/signal.c

## Purpose
Implements OpenRISC signal frame creation, signal delivery, and `rt_sigreturn` restoration logic.

## Important APIs/Data Structures
- functions: `restore_fp_state`, `save_fp_state`, `restore_sigcontext`, `_sys_rt_sigreturn`, `setup_sigcontext`, `align_sigframe`, `setup_rt_frame`, `handle_signal`
- data structures/types: `struct rt_sigframe`, `struct siginfo`, `struct ucontext`, `struct pt_regs`, `struct sigcontext`, `struct ksignal`
- macros/constants: `save_fp_state`, `restore_fp_state`

## Control Flow
The code builds a user-visible signal frame, copies register and signal-mask state into it, arranges the trampoline return address, and later `rt_sigreturn` validates and restores that saved context.

## Dependencies
- Direct includes: `linux/sched.h`, `linux/mm.h`, `linux/smp.h`, `linux/kernel.h`, `linux/signal.h`, `linux/errno.h`, `linux/wait.h`, `linux/ptrace.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `restore_fp_state`, `save_fp_state`, `restore_sigcontext`, `_sys_rt_sigreturn`, `setup_sigcontext`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
Signal frame code must preserve ABI layout exactly; a bad register save/restore or sigmask transition can strand tasks in loops or corrupt user execution state.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements. Signal-delivery, `sigaltstack`, and debugger tests provide the most credible runtime evidence.
