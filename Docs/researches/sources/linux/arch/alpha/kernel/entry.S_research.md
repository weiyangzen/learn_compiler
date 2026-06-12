# Research: sources/linux/arch/alpha/kernel/entry.S

## Purpose
This assembly file defines Alpha kernel entry points for interrupts, faults, system calls, context switches, signal-return trampolines, and FPU save/restore. It is the low-level bridge between PALcode-delivered register state and C handlers in the Alpha kernel.

## Important APIs/Data Structures
- Macros `SAVE_ALL`, `RESTORE_ALL`, `DO_SWITCH_STACK`, `UNDO_SWITCH_STACK`: establish the Alpha `pt_regs` stack frame and switch-stack conventions.
- Trap entry symbols `entInt`, `entArith`, `entMM`, `entIF`, `entUna`, `entDbg`, and `entSys`.
- `ret_from_sys_call`, `ret_to_user`, `work_pending`, `strace`: common return paths for syscalls and asynchronous work.
- `SYSCALL_SKIP_RETURN_RESTART_GATE`: enforces Alpha syscall return invariants when dispatch is skipped and gates restart eligibility.
- FPU helpers `__save_fpu` and `restore_fpu`.
- Task switch and process-entry symbols `alpha_switch_to`, `ret_from_fork`, `ret_from_kernel_thread`, `alpha_fork`, `alpha_vfork`, `alpha_clone`, `alpha_clone3`, `sys_sigreturn`, and `sys_rt_sigreturn`.

## Control Flow
Non-syscall entries save register state, compute `current` from the stack, and jump into C handlers like `do_entInt`, `do_page_fault`, or `do_entUnaUser`, then converge on `ret_from_sys_call`. `entSys` is specialized: it copies the incoming syscall number into saved `r1` and `r2`, checks tracing/seccomp flags, dispatches through `sys_call_table`, normalizes success/error returns into Alpha ABI form (`r0` plus `a3`), and returns through common work-processing logic. `ret_to_user` raises IPL, samples thread flags, handles reschedule/signal/notify work, optionally restores FPU state, then executes `PAL_rti`. Context switches go through `alpha_switch_to`, which saves FPU state if needed, performs `PAL_swpctx`, reconstructs `current`, and returns the previous task pointer.

## Dependencies
- Stack-layout constants from `<asm/asm-offsets.h>` and `<asm/thread_info.h>`.
- PAL operations from `<asm/pal.h>`.
- Syscall numbering and errno constants from `<asm/unistd.h>`, `<asm/errno.h>`, and `<linux/errno.h>`.
- Numerous C entry points referenced symbolically: `do_entInt`, `do_entArith`, `do_page_fault`, `do_work_pending`, `syscall_trace_enter`, `syscall_trace_leave`, `schedule`, `schedule_tail`, `sys_*` handlers, and `alpha_mv`.

## Integration Points
- Every Alpha exception/interrupt/system-call path enters here before reaching C code.
- Thread flags and status bits link directly to scheduler, signal, tracing, seccomp, and FPU-management subsystems.
- Machine vector fields `HAE_CACHE` and `HAE_REG` are restored during `RESTORE_ALL`.
- Exposes the architecture switch routine `alpha_switch_to` and special ABI wrappers such as `alpha_pipe`/signal return entry support indirectly through syscall conventions.

## Risks
- The file is ABI-critical: saved-register offsets, PAL expectations, and `pt_regs` layout must exactly match C definitions.
- Restart handling is subtle; this version carries extra logic to preserve original syscall numbers and block invalid restart states when dispatch is skipped.
- FPU save/restore depends on thread-status bits and precise ordering around preemption-sensitive regions.
- Return-to-user logic samples flags with interrupts masked; mistakes here produce missed work, wrong restart behavior, or corrupted returns.
- Assembly-only changes are hard to unit test and easy to break silently.

## Test/Build Signals
- Build signals: assembler/CFI correctness, symbol references to C handlers, and syscall-table linkage must all resolve for Alpha builds.
- Runtime signals: broken paths manifest as failed syscall returns, bad signal delivery, wrong restarts, context-switch corruption, or trap/interrupt crashes.
- There are no file-local tests; effective validation comes from booting Alpha kernels and exercising syscalls, signals, page faults, tracing, and task switching.
