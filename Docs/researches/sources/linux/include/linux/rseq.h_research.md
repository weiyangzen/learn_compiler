# Research: sources/linux/include/linux/rseq.h

## Purpose
This header declares the scheduler, signal, fork/exec, virtualization-exit, syscall-debug, and optional slice-extension hooks for restartable sequences.

## Important APIs/Data Structures
The active APIs include `rseq_handle_slowpath()`, `rseq_signal_deliver()`, `rseq_sched_switch_event()`, `rseq_sched_set_ids_changed()`, `rseq_force_update()`, `rseq_virt_userspace_exit()`, `rseq_reset()`, `rseq_execve()`, `rseq_fork()`, and `rseq_alloc_align()`. It also declares out-of-line helpers like `__rseq_handle_slowpath()` and `__rseq_signal_deliver()`. Debug and slice-extension hooks are `rseq_syscall()`, `rseq_syscall_enter_work()`, and `rseq_slice_extension_prctl()`.

## Control Flow
Context switch and CPU/MM-CID changes mark per-task rseq event bits and raise `TIF_RSEQ` or notify-resume work. Before returning to user mode, the slow/fast paths update user rseq IDs or abort a critical section. Signal delivery fixes up an interrupted rseq critical section before entering a signal frame. Fork either copies or resets rseq state depending on `CLONE_VM`; exec resets it.

## Dependencies
The active implementation depends on `CONFIG_RSEQ`, `linux/sched.h`, and `uapi/linux/rseq.h`. Behavior changes with `CONFIG_GENERIC_IRQ_ENTRY`, `CONFIG_GENERIC_ENTRY`, `CONFIG_HAVE_GENERIC_TIF_BITS`, `CONFIG_DEBUG_RSEQ`, and `CONFIG_RSEQ_SLICE_EXTENSION`.

## Integration Points
Scheduler, signal delivery, syscall entry/exit debug code, exec/fork paths, and hypervisor guest-entry code call these hooks. User-space ABI layout and alignment come from `struct rseq` in UAPI.

## Risks
Rseq state is per-task and highly timing-sensitive; missed event bits can leave user-space CPU/MM-CID fields stale or fail to abort critical sections. Legacy ABI v1 behavior differs from optimized v2 behavior, so callers must preserve compatibility. Architectures without generic TIF bits need the virtualization exit reraising path.

## Test/Build Signals
Build with `CONFIG_RSEQ`, `CONFIG_DEBUG_RSEQ`, generic entry variants, and slice extension on/off. Runtime tests should cover registration, CPU migration, fork with and without `CLONE_VM`, failed exec update, signal interruption inside critical sections, and guest-mode exit paths.
