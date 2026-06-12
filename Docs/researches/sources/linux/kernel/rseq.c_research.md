# Research: sources/linux/kernel/rseq.c

## Purpose
`rseq.c` implements restartable sequences syscall support and related slow-path handling. It manages per-task rseq registration, user ABI initialization, critical-section abort/fixup on preemption or signal delivery, debugfs controls, optional stats, and the optional rseq time-slice extension facility.

## Important APIs and Data Structures
- Main syscall: `SYSCALL_DEFINE4(rseq, struct rseq __user *, rseq, u32, rseq_len, int, flags, u32, sig)`.
- Optional syscall: `SYSCALL_DEFINE0(rseq_slice_yield)` under `CONFIG_RSEQ_SLICE_EXTENSION`.
- Slow-path entry points include `__rseq_handle_slowpath()`, `__rseq_signal_deliver()`, `__rseq_debug_syscall_return()`, and `rseq_syscall_enter_work()`.
- Registration helpers include `rseq_register()`, `rseq_unregister()`, `rseq_reregister()`, `rseq_length_valid()`, and `rseq_reset_ids()`.
- Debug and stats state includes `rseq_debug_enabled`, per-CPU `struct rseq_stats`, debugfs `debug`, `stats`, and optional `slice_ext_nsec` files.
- Slice-extension state includes `struct slice_timer`, per-CPU `slice_timer`, `rseq_slice_ext_nsecs`, and `rseq_slice_extension_key`.

## Control Flow
Registration starts in `sys_rseq`. Unregister requests are routed to `rseq_unregister()`. New registrations validate flags and length/alignment, initialize the user ABI fields using scoped user writes, store `usrptr`, length, and signature in `current->rseq`, mark ABI version, and force an ID update before returning to user mode. Re-registration only accepts the same address, length, and signature and returns `-EBUSY`.

Slow-path updates are entered from notify-resume via `__rseq_handle_slowpath()`. `rseq_slowpath_update_usr()` ignores NULL regs, exiting tasks, and non-rseq notifications; otherwise it atomically samples and clears scheduler event state with interrupts guarded, computes CPU, NUMA node, and mm CID IDs, and calls `rseq_update_usr()`. User-access failure clears the error bit and sends `SIGSEGV`.

Signal delivery first calls `rseq_handle_cs()` to read the user's `rseq_cs` pointer and update or abort an active critical section. Legacy v1 mode forces an ID update before returning to user space. Debug syscall return handling checks whether a syscall occurred inside a critical section and terminates the task on invalid state.

Debugfs initialization creates `/sys/kernel/debug/rseq/debug`, optional stats, and optional slice extension tuning. The debug file toggles a static key. Stats aggregate per-CPU counters into a seq-file snapshot.

With slice extension enabled, the kernel can arm a per-CPU hrtimer when a user critical section receives a time slice grant. Timer expiry requests rescheduling if the same task is still current and granted. Syscall entry work cancels the timer, revokes or yields the grant, updates stats, clears user slice control, and may reschedule. `prctl` support toggles per-task slice extension enablement after validating kernel support, rseq v2 registration, and user ABI flags.

## Dependencies
This file depends on scheduler task state, user-access helpers, debugfs, seq-file, hrtimers, static keys, tracepoints, syscall-work flags, signal delivery, prctl constants, per-CPU stats, and rseq helpers declared in rseq-related headers. Several behaviors are gated by `CONFIG_TRACEPOINTS`, `CONFIG_RSEQ_STATS`, `CONFIG_DEBUG_RSEQ`, `CONFIG_GENERIC_IRQ_ENTRY`, and `CONFIG_RSEQ_SLICE_EXTENSION`.

## Integration Points
The scheduler and entry/exit-to-user paths call the slow-path hooks to keep user rseq IDs coherent and abort interrupted critical sections. Signal delivery integrates through `__rseq_signal_deliver()`. Debugfs exposes runtime control and observability. The prctl path integrates slice-extension policy. Tracepoints integrate update and IP-fixup instrumentation.

## Risks
The code is highly sensitive to user memory faults, ordering around preemption and interrupt disabling, ABI version compatibility, and exact critical-section IP fixup semantics. Incorrect clearing of event bits can miss required user updates. Slice-extension timer handling depends on CPU-local timer state and current-task cookies; races around syscall entry, interrupt expiry, and scheduling are carefully constrained but easy to regress. Debug behavior intentionally turns consistency failures into `SIGSEGV`.

## Test and Build Signals
Build coverage depends on rseq, debugfs, stats, tracepoint, generic entry, and slice-extension configs. Runtime signals include debugfs `rseq/debug`, optional `rseq/stats`, optional `rseq/slice_ext_nsec`, trace events, syscall return codes such as `-EINVAL`, `-EFAULT`, `-EBUSY`, `-EPERM`, `-ENOTSUPP`, and fatal `SIGSEGV` on ABI or user-memory inconsistency. Functional tests should exercise v1/v2 registration, unregister validation, signal/preemption abort paths, and slice yield/revocation if enabled.
