# Research: sources/linux/include/linux/thread_info.h

## Purpose
Provides generic low-level thread-info accessors, thread flag operations, syscall-work abstractions, stack-frame classification constants, and architecture task-structure hooks.

## Important APIs/Data Structures
The header defines stack classification constants, optional `enum syscall_work_bit`, `SYSCALL_WORK_*` masks, `current_thread_info()`, `set_restart_fn()`, thread flag set/clear/test wrappers, syscall-work set/test/clear wrappers, `tif_need_resched()`, `arch_within_stack_frames()`, `arch_setup_new_exec()`, and task-structure arch hooks.

## Control Flow
Entry, syscall, scheduler, and signal paths set thread flags or syscall-work bits. Return-to-user and scheduling code test those flags to decide whether to reschedule, notify, trace, audit, run seccomp, or handle restart blocks.

## Dependencies
This header depends on core types, limits, bug checks, restart blocks, errno, bit operations, `asm/thread_info.h`, and sometimes `asm/current.h`.

## Integration Points
Architecture thread-info definitions, generic entry code, restartable syscalls, scheduler preemption, seccomp, ptrace, audit, rseq, and stack validation meet here.

## Risks
The `CONFIG_THREAD_INFO_IN_TASK` path avoids circular includes by conditionally including `asm/current.h`. Lazy resched and rseq defaults alias other flags if architectures do not define them. Noinstr callers rely on `__always_inline` flag reads.

## Test/Build Signals
Build generic-entry and non-generic-entry architectures, with and without thread-info-in-task. Tests should exercise syscall tracing flags, resched flags, restart blocks, and architecture task duplication/release hooks.
