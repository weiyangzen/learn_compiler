# Research: sources/linux/arch/arm/kernel/ptrace.c

## Purpose
This file implements ARM ptrace, register-set exposure, software breakpoint handling, hardware breakpoint plumbing, and syscall tracing hooks.

## Important APIs/data structures
- Register metadata helpers: `regs_query_register_offset()`, `regs_query_register_name()`, `regs_within_kernel_stack()`, `regs_get_kernel_stack_nth()`.
- Core ptrace operations: `arch_ptrace()`, `ptrace_read_user()`, `ptrace_write_user()`.
- Breakpoint support: `ptrace_break()`, `arm_break_hook`, `thumb_break_hook`, `thumb2_break_hook`.
- HW-breakpoint helpers: `clear_ptrace_hw_breakpoint()`, `flush_ptrace_hw_breakpoint()`, `ptrace_gethbpregs()`, `ptrace_sethbpregs()`.
- Regset implementations: `gpr_get/set`, `fpa_get/set`, `vfp_get/set`, `user_arm_view`.
- Syscall tracing: `syscall_trace_enter()`, `syscall_trace_exit()`, `report_syscall()`.
- Data structures: `regoffset_table`, `struct perf_event` breakpoint slots in `thread.debug.hbp[]`.

## Control flow
Initialization registers undefined-instruction hooks that turn ARM/Thumb breakpoint encodings into `SIGTRAP`.

`arch_ptrace()` dispatches legacy `PTRACE_*` requests and regset-based requests, including GPR/FPA/VFP transfer, thread-local storage queries, syscall override, and hardware breakpoint register emulation. User register writes are validated through `valid_user_regs()` before committing to the task’s saved `pt_regs`.

Hardware breakpoint support lazily allocates per-task perf events, translates between virtual ptrace register numbering and breakpoint slots, encodes/decodes ARM debug control registers, and unregisters events during task cleanup.

Syscall tracing hooks report entry/exit to ptrace, seccomp, audit, and tracepoints, allowing tracers or seccomp to alter the syscall number before execution.

## Dependencies
- Generic ptrace, security, audit, regset, and perf subsystems.
- ARM trap registration through `<asm/traps.h>`.
- ARM syscall helpers through `<asm/syscall.h>`.
- HW-breakpoint core through `<linux/hw_breakpoint.h>`.

## Integration points
- Called from generic ptrace and syscall entry/exit infrastructure.
- Shares undefined-instruction hook infrastructure with `traps.c`.
- Cooperates with process/thread lifecycle code in `process.c` for breakpoint cleanup.

## Risks
- Incorrect register validation would allow malformed user register state.
- Ptrace hardware-breakpoint virtualization is subtle and must stay consistent with ARM debug architecture and perf breakpoint APIs.
- Syscall tracing ordering matters: ptrace runs before seccomp, then tracepoints/audit use the possibly modified syscall.

## Test/build signals
- Config gates include `CONFIG_IWMMXT`, `CONFIG_VFP`, `CONFIG_HAVE_HW_BREAKPOINT`, and seccomp-related options.
- Runtime validation includes working GDB/strace behavior, correct breakpoint traps in ARM/Thumb modes, and functional hardware watchpoints without leaking across fork/exit.
