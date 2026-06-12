# Research: sources/linux/arch/sparc/kernel/process_64.c

## Purpose
This file implements SPARC64-specific task, idle, debug, and register-window management. It handles hypervisor-aware idle entry, CPU backtrace and PMU snapshots, thread teardown and duplication, user register-window synchronization, user-window fault repair, and wait-channel lookup.

## Important APIs/Data Structures
- Idle and CPU-hotplug hooks: `arch_cpu_idle()`, `arch_cpu_idle_dead()`.
- Debug and diagnostics: `show_regs()`, `arch_trigger_cpumask_backtrace()`, sysrq handlers for global register and PMU dumps.
- Thread state: `exit_thread()`, `flush_thread()`, `copy_thread()`, `arch_dup_task_struct()`, `__get_wchan()`.
- Window helpers: `synchronize_user_stack()`, `fault_in_user_windows()`, `clone_stackframe()`, `shift_window_buffer()`.
- Snapshot storage: `union global_cpu_snapshot`, `struct global_reg_snapshot`, `struct global_pmu_snapshot`.

## Control Flow
`arch_cpu_idle()` chooses either watchdog touch on non-hypervisor systems or a sun4v yield sequence that temporarily clears `PSTATE_IE`, invokes `sun4v_cpu_yield()`, and restores interrupt state. `show_regs()` prints trap state and current register-window contents, including compat window decoding when needed. `arch_trigger_cpumask_backtrace()` serializes access with `global_cpu_snapshot_lock`, captures local state, triggers remote CPU snapshots, polls for completion, and prints per-CPU register summaries. PMU snapshot logic follows the same pattern behind sysrq registration. `flush_thread()` clears MMU/TSB and FPU state for the current task; `exit_thread()` drops user trap allocations with simple refcount-like semantics on `utraps[0]`. `synchronize_user_stack()` and `fault_in_user_windows()` flush buffered windows into userspace stacks, either compacting successful writes or forcing `SIGSEGV`/`SIGBUS` on alignment and copy failures. `copy_thread()` builds the child trap frame, supports kernel threads and user threads, clones user stack frames when the child stack changes, updates `utraps`, and applies either regular `clone3()` or SunOS-style return conventions. `arch_dup_task_struct()` lazily reflects ADI MCDPER hardware state into thread flags before structure copy.

## Dependencies
- Hypervisor and CPU facilities: `sun4v_cpu_yield()`, `scheduler_poke()`, `cpu_play_dead()`, `pcr_ops`, `sun4v_chip_type`.
- Low-level stack and window helpers: `flushw_all()`, `flush_user_windows()`, `kstack_valid()`, `test_thread_64bit_stack()`.
- MMU/context hooks: `tsb_context_switch()`.
- Debug integration: sysrq registration, NMI watchdog touch, SMP helpers.

## Integration Points
`process.c` relies on this file’s `copy_thread()` and `synchronize_user_stack()` for 64-bit and compat process creation. `rtrap_64.S` calls `fault_in_user_windows()` on trap return. Ptrace, signal, and context-management code consume the same register-window, FPU, and trap-frame layouts maintained here. `setup_64.c` runtime patching and CPU feature initialization also influence behavior indirectly through hypervisor and ADI paths.

## Risks
This file sits on several fragile boundaries: hypervisor sleep semantics, live CPU snapshot coordination, SPARC window-buffer draining, compat versus native user stacks, and ADI state propagation. Bugs here can surface as silent user-state corruption, hangs in trap return, or misleading diagnostic dumps. The polling-based snapshot collection intentionally avoids stronger synchronization and may trade completeness for liveness.

## Test/Build Signals
Build-time signals include `CONFIG_HOTPLUG_CPU`, `CONFIG_COMPAT`, and `CONFIG_MAGIC_SYSRQ` branches plus core-init registration of sysrq keys. Runtime signals are successful trap return with buffered windows, working sysrq CPU dumps, correct `fork`/kernel-thread startup, and absence of user-window fault logs such as the `uwfault32`/`uwfault64` messages.
