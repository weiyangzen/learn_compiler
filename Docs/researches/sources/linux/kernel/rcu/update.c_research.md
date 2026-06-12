# Research: sources/linux/kernel/rcu/update.c

## Purpose
`update.c` contains common RCU update-side support shared across RCU implementations. It defines module parameters for expedited/normal GP policy and stall handling, lockdep maps, debug-object handling for `rcu_head`, synchronous GP wait helpers, early boot self-tests, and RCU torture integration glue.

## Important APIs/Data Structures
- Module parameters include `rcu_expedited`, `rcu_normal`, `rcu_normal_after_boot`, stall suppression/timeouts, stall ftrace dumping, and early self-test controls.
- `rcu_gp_is_normal()`, `rcu_gp_is_expedited()`, `rcu_expedite_gp()`, and `rcu_unexpedite_gp()` control global grace-period urgency.
- `rcu_async_should_hurry()`, `rcu_async_hurry()`, and `rcu_async_relax()` control lazy asynchronous callback policy when `CONFIG_RCU_LAZY` is enabled.
- `rcu_end_inkernel_boot()` transitions out of boot urgency and records `rcu_boot_ended`.
- Lockdep maps include `rcu_lock_map`, `rcu_bh_lock_map`, `rcu_sched_lock_map`, and `rcu_callback_map`.
- `rcu_read_lock_held()`, `rcu_read_lock_bh_held()`, `rcu_read_lock_sched_held()`, and `rcu_read_lock_any_held()` answer debug read-side state queries.
- `wakeme_after_rcu()` and `__wait_rcu_gp()` implement common callback-backed waits for one or more RCU flavors.
- Debug-object helpers include `init_rcu_head()`, `destroy_rcu_head()`, `init_rcu_head_on_stack()`, `destroy_rcu_head_on_stack()`, and `rcuhead_debug_descr`.

## Control Flow
At early boot, RCU starts with expedited and hurry nesting initialized. `rcu_set_runtime_mode()` runs as a core initcall, exercises synchronous primitives when PROVE_RCU is enabled, switches `rcu_scheduler_active` to running, enables queued `kfree_rcu()` behavior, and retests. Later `rcu_end_inkernel_boot()` drops the initial expedited/hurry nesting and may force normal GP mode after boot.

Debug lockdep queries first call `rcu_read_lock_held_common()`, which suppresses false positives when lockdep is disabled, RCU is not watching, or the CPU is offline. If common checks do not decide, the flavor-specific function consults lockdep maps or context state such as preemptibility and softirq/IRQ disablement.

`__wait_rcu_gp()` initializes one on-stack `rcu_head` and completion per distinct callback function, queues callbacks through each requested `call_rcu`-style API, waits for completions in the requested task state, and destroys debug-object state. The Tiny RCU special case can skip `call_rcu` because `synchronize_rcu()` may just sleep directly.

When `CONFIG_PROVE_RCU` is enabled, early self-tests queue normal RCU, SRCU, and `kfree_rcu()` callbacks, then a late initcall verifies barriers and callback counts. `rcupdate_announce_bootup_oddness()` prints non-default update-side settings for boot diagnostics.

## Dependencies
- Core RCU headers and tracepoint definitions from `rcu.h` and `rcupdate_trace.h`.
- Lockdep, debugobjects, completions, task states, SRCU, kfree_rcu, module parameters, scheduler affinity helpers, torture-test options, and kernel initcall infrastructure.
- Configuration gates include `CONFIG_TINY_RCU`, `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_DEBUG_OBJECTS_RCU_HEAD`, `CONFIG_TREE_RCU`, `CONFIG_RCU_TRACE`, `CONFIG_RCU_TORTURE_TEST`, `CONFIG_LOCK_TORTURE_TEST`, `CONFIG_TRIVIAL_PREEMPT_RCU`, `CONFIG_RCU_STALL_COMMON`, and `CONFIG_PROVE_RCU`.

## Integration Points
- Public RCU synchronization APIs and wrappers use the exported GP policy helpers to decide normal versus expedited behavior.
- Lockdep assertions throughout the kernel call the exported read-lock-held helpers.
- Stack-allocated `rcu_head` use in synchronous waits depends on the exported debug-object helpers.
- RCU stall warning implementation in `tree_stall.h` consumes the stall globals defined here.
- Torture modules use `do_trace_rcu_torture_read()` and `torture_sched_setaffinity()`.
- `tasks.h` is included at the end, making RCU Tasks functionality part of this common update compilation unit.

## Risks
- Expedite and async hurry nesting counters are reference-count-like; unbalanced calls can leave the whole system in expedited or lazy mode unexpectedly.
- Lockdep-held queries are best-effort outside debug-lock builds and can mask incorrect assumptions if used as hard correctness checks.
- `__wait_rcu_gp()` must deduplicate identical callback functions or it would queue redundant completions and destroy debug objects twice.
- Early boot tests run before the system is fully initialized, so allocation, SRCU, and callback ordering paths need conservative checks.
- Stall module parameters are global policy knobs and can hide real stalls or create noisy diagnostics if misconfigured.

## Test/Build Signals
- PROVE_RCU builds should print synchronous and early self-test messages and avoid late callback-count warnings.
- Lockdep builds should export and use all lock maps without false positives during boot, idle, or offline CPU windows.
- Debug-object builds should catch invalid `rcu_head` lifecycle without affecting non-debug builds.
- Tiny RCU, Tree RCU, RCU trace, torture, and trivial preempt configurations each select different compile-time branches.
- Boot logs from `rcupdate_announce_bootup_oddness()` are useful signals for non-default RCU policy.
