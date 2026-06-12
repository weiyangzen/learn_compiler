# Research: sources/linux/kernel/rcu/tree_nocb.h

## Purpose
`tree_nocb.h` implements Tree RCU callback offloading for `CONFIG_RCU_NOCB_CPU`. It lets selected CPUs avoid invoking their own RCU callbacks by handing callback queue management to per-group grace-period kthreads and per-CPU callback kthreads. The file also supplies no-op stubs for non-NOCB builds so the rest of Tree RCU can call a stable internal interface.

## Important APIs/Data Structures
- `rcu_nocb_mask` records CPUs whose callbacks are offloaded, populated by `rcu_nocbs=`, `nohz_full`, `isolcpus`, or default-all configuration.
- `rcu_nocb_poll`, `nocb_nobypass_lim_per_jiffy`, and `rcu_nocb_gp_stride` tune polling, bypass-list throttling, and GP-kthread grouping.
- Per-CPU `struct rcu_data` fields used here include `cblist`, `nocb_bypass`, `lazy_len`, `nocb_lock`, `nocb_bypass_lock`, `nocb_gp_lock`, `nocb_cb_wq`, `nocb_gp_wq`, `nocb_state_wq`, `nocb_cb_kthread`, `nocb_gp_kthread`, `nocb_gp_rdp`, and `nocb_head_rdp`.
- `call_rcu_nocb()` is the enqueue path for offloaded callbacks; it delegates to `rcu_nocb_try_bypass()`, `rcutree_enqueue()`, and `__call_rcu_nocb_wake()`.
- `rcu_nocb_gp_kthread()` and `rcu_nocb_cb_kthread()` are the worker loops for grace-period waiting and callback invocation.
- Exported controls include `rcu_nocb_cpu_deoffload()`, `rcu_nocb_cpu_offload()`, `rcu_nocb_flush_deferred_wakeup()`, `rcu_bind_current_to_nocb()`, and, under `CONFIG_RCU_LAZY`, lazy-flush jiffies getters/setters.
- `show_rcu_nocb_state()` and `show_rcu_nocb_gp_state()` produce diagnostic state for RCU stall and GP dumps.

## Control Flow
Boot parsing first marks NOCB CPUs through `rcu_nocb_setup()` and optional polling through `parse_rcu_nocb_poll()`. `rcu_init_nohz()` merges NO_HZ_FULL/default masks, validates them, marks selected `rcu_segcblist` instances as offloaded, optionally registers the lazy-RCU shrinker, and calls `rcu_organize_nocb_kthreads()` to assign callback CPUs to GP-kthread representatives.

During `call_rcu()`, `call_rcu_nocb()` attempts the low-contention direct `cblist` path or the high-rate `nocb_bypass` path. `rcu_nocb_try_bypass()` decides based on boot state, jiffy-local enqueue rate, bypass queue age, queue size, and lazy-callback state. If a queue transition can leave a GP kthread asleep, `__call_rcu_nocb_wake()` either wakes it immediately or arranges a deferred timer wakeup.

`nocb_gp_wait()` scans every `rdp` assigned to the current GP kthread, flushes bypass callbacks when needed, advances callback segments after grace periods, wakes callback kthreads for ready callbacks, waits for the next needed GP, and processes queued offload/deoffload toggles. `nocb_cb_wait()` waits for ready callbacks, invokes `rcu_do_batch()` under the expected callback context, and rechecks whether the GP thread must be nudged.

Runtime offload toggling is restricted to offline CPUs by `rcu_nocb_cpu_toggle_offload()`. Deoffload drains callbacks with `rcu_barrier()`, parks the callback kthread, asks the GP kthread to remove the `rdp`, and waits for `SEGCBLIST_OFFLOADED` to clear; offload performs the reverse and unparks the callback kthread.

## Dependencies
- Internal Tree RCU state and helpers from `tree.c`/`rcu.h`, including `struct rcu_state`, `struct rcu_data`, `struct rcu_node`, `rcu_segcblist`, `rcu_cblist`, `rcu_advance_cbs()`, `rcu_gp_kthread_wake()`, `rcu_do_batch()`, and tracepoints.
- Kernel kthreads, timers, simple wait queues, raw spinlocks, mutexes, CPU masks, CPU hotplug locking, scheduler affinity, and shrinker APIs.
- Configuration gates: `CONFIG_RCU_NOCB_CPU`, `CONFIG_RCU_LAZY`, `CONFIG_NO_HZ_FULL`, `CONFIG_RCU_NOCB_CPU_DEFAULT_ALL`, `CONFIG_RCU_NOCB_CPU_CB_BOOST`, and `CONFIG_SMP`.

## Integration Points
- Included by Tree RCU internals rather than compiled as a standalone translation unit.
- `call_rcu()` uses this path when an `rdp` is offloaded; non-offloaded builds get stubs that preserve call signatures.
- NO_HZ_FULL and CPU isolation feed the offload mask to reduce jitter on isolated CPUs.
- CPU hotplug creates and parks/unparks NOCB kthreads through `rcu_spawn_cpu_nocb_kthread()` and offload toggling.
- RCU stall diagnostics call `show_rcu_nocb_state()` to include callback-offload backlog and kthread state.
- Lazy callback memory pressure is integrated through a shrinker that flushes lazy bypass queues.

## Risks
- Lock ordering is subtle: `nocb_lock`, `nocb_bypass_lock`, `nocb_gp_lock`, `nocb_mutex`, CPU hotplug locks, and rcu-node locks protect overlapping state.
- A missed wakeup or stale deferred timer can strand callbacks on `nocb_bypass` or delay grace-period progress.
- `lazy_len` must stay consistent with `nocb_bypass`; a mismatch can defer non-lazy callbacks as if they were lazy.
- Runtime offload/deoffload assumes CPUs are offline and callback lists are drained; violating that can race callback enqueue and worker ownership.
- GP-kthread grouping by stride affects scalability and latency; poor grouping can concentrate callback pressure.
- Non-NOCB stubs deliberately warn on unreachable enqueue/wakeup paths, so callers must honor offload-state checks.

## Test/Build Signals
- Build coverage should include both `CONFIG_RCU_NOCB_CPU=y` and disabled builds to exercise implementation and stubs.
- Relevant runtime signals include boot logs listing offloaded CPUs, `rcu_nocb_poll` mode, and NOCB kthread creation failures.
- RCU torture, CPU hotplug, NO_HZ_FULL, and callback flood tests should cover bypass flushing, deferred wakeups, and offload toggles.
- `show_rcu_gp_kthreads()` output should expose stuck GP/CB kthreads, bypass backlog, and callback segment counts during failure analysis.
- With `CONFIG_RCU_LAZY`, memory pressure should drive the lazy shrinker and flush pending lazy callbacks without deadlock on `nocb_mutex`.
