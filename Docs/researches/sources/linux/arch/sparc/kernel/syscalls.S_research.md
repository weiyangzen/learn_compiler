# Research: sources/linux/arch/sparc/kernel/syscalls.S

## Purpose
This file contains the SPARC64 assembly syscall entry/exit glue and a handful of tiny syscall wrappers. It bridges low-level trap-register state with C syscall implementations, handles tracing/audit/seccomp hooks, manages SPARC-specific return semantics, and provides assembly entry points for exec, fork/clone, signal return, and exit paths.

## Important APIs/data structures
- Wrapper entry points: `sys64_execve`, `sys64_execveat`, `sunos_execv`, `sys32_execve`, `sys32_execveat`, `sys32_sigstack`, `sys32_sigreturn`, `sys_rt_sigreturn`, `sys32_rt_sigreturn`, `sys_vfork`, `sys_fork`, `sys_clone`, `__sys_clone3`.
- Core dispatch entry points: `linux_sparc_syscall32`, `linux_sparc_syscall`, `linux_syscall_trace32`, `linux_syscall_trace`, `ret_sys_call`, `linux_syscall_trace2`, `linux_sparc_ni_syscall`.
- Post-fork/exit helpers: `ret_from_fork`, `sparc_exit_group`, `sparc_exit`.
- Key state: syscall tables `sys_call_table32`, `sys_call_table64`, `thread_info` flags (`TI_FLAGS`, `TI_SYS_NOERROR`, `TI_NEW_CHILD`, `TI_WSAVED`), pt_regs slots, and `TSTATE` carry bits.

## Control flow
- Exec wrappers flush register windows and tail-jump into the corresponding C syscall.
- Signal-return wrappers build a pt_regs pointer from the trap frame and call `do_*sigreturn*`, then run syscall-exit tracing if needed before returning to trap exit.
- `linux_sparc_syscall32` and `linux_sparc_syscall` are the fast syscall paths: validate syscall number, load the target entry from the proper table, marshal up to six arguments from saved input registers, check tracing/audit/seccomp/nohz flags, and call the target.
- Trace-enabled paths invoke `syscall_trace_enter`, reload potentially modified registers, then dispatch similarly through the syscall table.
- `ret_sys_call` stores the return value, interprets negative errno ranges, updates carry condition codes for success/failure, handles `force_successful_syscall_return()`, advances `TPC/TNPC`, and optionally invokes `syscall_trace_leave`.
- `ret_from_fork` clears `new_child`, runs `schedule_tail()`, and optionally calls a kernel thread function stored in `%g1/%g2`.
- `sparc_exit` and `sparc_exit_group` normalize window state before jumping into the generic exit syscalls.

## Dependencies
- SPARC trap frame layout and thread-info offsets.
- C helpers such as `syscall_trace_enter`, `syscall_trace_leave`, `do_rt_sigreturn`, `sparc_clone`, `schedule_tail`, and many syscall implementations.
- Generated syscall tables assembled elsewhere.

## Integration points
- Central integration point between trap handlers and the full syscall layer on SPARC64.
- Works with `systbls_64.S`, `systbls_32.S`, and generated syscall-table headers.
- Supports compat entry paths when `CONFIG_COMPAT` is enabled.

## Risks
- ABI correctness depends on exact register and carry-bit handling; subtle mistakes change userspace-visible syscall success/failure semantics.
- Trace paths reload registers after `syscall_trace_enter`, so entry/exit tooling can legitimately rewrite syscall numbers or arguments.
- Window flushes and exit normalization are SPARC-specific and required for correctness, not only performance.

## Test/build signals
- Build signal is successful assembly against current thread-info offsets and syscall table symbols.
- Runtime validation spans all syscalls, but especially compat exec/signal return, clone/fork return paths, tracing/audit hooks, and errno/carry behavior.
- Breakage here would surface as broad userspace syscall failures rather than targeted kernel warnings.
