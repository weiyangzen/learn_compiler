# Research: sources/linux/kernel/ptrace.c

## Purpose

`ptrace.c` provides architecture-neutral ptrace infrastructure: attach permission checks, tracer/tracee parent linkage, tracee stop/freezing semantics, common ptrace request handling, process memory access helpers, syscall/regset inspection, detach/exit cleanup, and compat syscall support.

## Important APIs and Data Structures

- Public helpers include `ptrace_access_vm()`, `__ptrace_link()`, `__ptrace_unlink()`, `exit_ptrace()`, `ptrace_readdata()`, `ptrace_writedata()`, `ptrace_request()`, `generic_ptrace_peekdata()`, `generic_ptrace_pokedata()`, and compat request/syscall entry points.
- Syscalls are `SYSCALL_DEFINE4(ptrace, ...)` and `COMPAT_SYSCALL_DEFINE4(ptrace, ...)`.
- Key internal helpers are `ptrace_attach()`, `ptrace_traceme()`, `ptrace_check_attach()`, `__ptrace_may_access()`, `ptrace_resume()`, `ptrace_detach()`, signal-info helpers, regset helpers, and syscall-info helpers.
- State fields used heavily include `task_struct::ptrace`, `parent`, `real_parent`, `ptrace_entry`, `ptraced`, `jobctl`, `exit_code`, `last_siginfo`, and `ptracer_cred`.

## Control Flow

`PTRACE_TRACEME` links the current task to its real parent after LSM approval. `PTRACE_ATTACH` and `PTRACE_SEIZE` validate options, deny kernel threads/self-thread-group attaches, check credentials and dumpability, take `cred_guard_mutex` to avoid exec credential races, install ptrace flags under `tasklist_lock`, and stop or seize the tracee. Later operations call `ptrace_check_attach()` to verify the child belongs to the caller and, unless ignored, freeze it in `TASK_TRACED` before dispatching to `arch_ptrace()`.

Common requests handled by `ptrace_request()` include memory peek/poke, options, event messages, signal info and masks, interrupt/listen/detach, resume/singlestep/syscall modes, seccomp filter/metadata, rseq configuration, syscall user dispatch config, regsets, and syscall-info get/set. Detach clears tracing state, restores parentage and group-stop semantics, and wakes the tracee as needed. Tracer exit walks all traced children, applies `PT_EXITKILL`, and reaps traced zombies when appropriate.

## Dependencies

This file depends on tasklist and sighand locking, scheduler/job-control state, credentials and user namespaces, capabilities, dumpability, LSM hooks, audit, proc connector notifications, signals, memory-management helpers (`get_task_mm()`, `access_remote_vm()`), uaccess, regsets, seccomp, rseq, syscall user dispatch, architecture ptrace/syscall hooks, and compat ABI helpers.

## Integration Points

Architectures provide `arch_ptrace()`, `compat_arch_ptrace()`, regset views, and stepping controls. Procfs and other sensitive readers use `ptrace_may_access()`-style checks. Seccomp, rseq, syscall user dispatch, audit, proc connector, and coredump/dumpability policies all feed into ptrace behavior. User space reaches this file through `ptrace(2)`.

## Risks

Permission checks are security-critical and rely on correct credential mode flags, dumpability ordering, namespace capability checks, and LSM enforcement. Tracee state transitions race with signals, group stops, exit, and exec, so `tasklist_lock`, `siglock`, `cred_guard_mutex`, and `JOBCTL_PTRACE_FROZEN` handling must remain precise. Compat paths must preserve ABI sizes. Memory access uses forced GUP-style remote VM access and must not bypass attach authorization.

## Test and Build Signals

Build signals vary with `CONFIG_COMPAT`, `CONFIG_HAVE_ARCH_TRACEHOOK`, `CONFIG_RSEQ`, `CONFIG_SECCOMP`, and architecture stepping support. Runtime signals include successful `strace`/debugger attach-detach, denied attaches across privilege or nondumpable boundaries, correct `PTRACE_SEIZE` interrupt/listen behavior, valid regset/syscall info transfer, seccomp metadata retrieval, and compat debugger operation on supported architectures.
