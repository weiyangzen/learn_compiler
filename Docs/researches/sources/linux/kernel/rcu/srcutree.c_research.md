# Research: sources/linux/kernel/rcu/srcutree.c

## Purpose

`srcutree.c` implements hierarchical Sleepable RCU (SRCU): per-`srcu_struct` grace-period tracking, reader counters, callback enqueue/invocation, barriers, expedited grace periods, boot/module initialization, cleanup, and torture-test observability. It is the scalable Tree SRCU implementation used when SRCU must allow sleeping readers while still providing RCU-style grace-period ordering.

The file supports both dynamically initialized SRCU domains (`init_srcu_struct*()`) and static/global domains that need first-use or module-load initialization. It can run small single-queue SRCU domains and transition them to a larger per-node/per-CPU combining tree when requested by boot policy, torture policy, or contention.

## Important APIs/Data Structures

- `struct srcu_struct`, `struct srcu_usage`, `struct srcu_data`, and `struct srcu_node` are the central state holders. This file initializes and mutates their fields, including `srcu_gp_seq`, `srcu_gp_seq_needed`, `srcu_gp_seq_needed_exp`, per-CPU `srcu_cblist`, `srcu_ctrp`, reader counters, barrier state, work items, timers, and combining-tree nodes.
- Initialization APIs:
  - `init_srcu_struct()`, `init_srcu_struct_fast()`, and `init_srcu_struct_fast_updown()` initialize dynamic SRCU domains for normal, fast-reader, and fast-up/down reader flavors.
  - Under lockdep builds, `__init_srcu_struct*()` variants also initialize lockdep maps.
  - `cleanup_srcu_struct()` tears down a dynamic domain after readers and callbacks are gone.
- Read-side primitive backends:
  - `__srcu_read_lock()` increments the current per-CPU lock counter and returns the index used by the matching unlock.
  - `__srcu_read_unlock()` increments the matching unlock counter.
  - `__srcu_read_lock_nmisafe()` and `__srcu_read_unlock_nmisafe()` use atomic operations for NMI-safe readers when `CONFIG_NEED_SRCU_NMI_SAFE` is enabled.
  - `__srcu_check_read_flavor()` validates that a domain and CPU are not mixing incompatible reader flavors.
- Update-side APIs:
  - `call_srcu()` queues a callback through `__call_srcu()` and `srcu_gp_start_if_needed()`.
  - `synchronize_srcu()` and `synchronize_srcu_expedited()` wait by queueing a completion callback and waiting for it.
  - `get_state_synchronize_srcu()`, `start_poll_synchronize_srcu()`, and `poll_state_synchronize_srcu()` provide cookie-based polling.
  - `srcu_barrier()` waits for already queued SRCU callbacks.
  - `srcu_expedite_current()` posts a self-reposting callback to force the current/following grace period toward expedited handling.
  - `srcu_batches_completed()`, `srcutorture_get_gp_data()`, and `srcu_torture_stats_print()` expose state for diagnostics and torture tests.
- Key helpers:
  - `init_srcu_struct_nodes()` builds the hierarchical `srcu_node` combining tree and maps each `srcu_data` to a leaf.
  - `srcu_funnel_gp_start()` and `srcu_funnel_exp_start()` propagate grace-period demand up the tree.
  - `srcu_advance_state()`, `srcu_gp_start()`, `srcu_flip()`, and `srcu_gp_end()` implement the grace-period state machine.
  - `srcu_invoke_callbacks()`, `process_srcu()`, `srcu_irq_work()`, and `srcu_delay_timer()` handle workqueue/timer callback progression.

## Control Flow

Initialization starts in `init_srcu_struct_fields()`: it allocates `srcu_usage` and per-CPU `srcu_data` for dynamic domains, initializes mutexes, spinlocks, counters, delayed work, irq work, barrier state, and the current reader-counter pointer. `init_srcu_struct_data()` prepares each per-CPU callback list and timer. If sizing policy says to start big, `init_srcu_struct_nodes()` allocates and wires the combining tree. Static domains use `check_init_srcu_struct()` to complete runtime initialization on first update-side use.

Reader entry reads `ssp->srcu_ctrp`, increments the chosen per-CPU lock counter, and executes a memory barrier before the protected critical section can proceed. Reader exit executes the complementary barrier and increments the matching unlock counter. The update side later scans these lock/unlock sums to determine whether pre-existing readers remain.

`call_srcu()` reaches `srcu_gp_start_if_needed()`. That helper briefly enters an NMI-safe SRCU read-side section to avoid sequence wrap races, chooses either the boot CPU or local CPU `srcu_data`, enqueues/accelerates the callback on the segmented callback list, snapshots the required grace-period sequence, records per-CPU need, and funnels the request toward the root. If no grace period is active, `srcu_funnel_gp_start()` calls `srcu_gp_start()` and schedules either irq work or early-boot list processing.

`process_srcu()` runs from `rcu_gp_wq`. It calls `srcu_advance_state()`, computes a retry delay with `srcu_get_delay()`, throttles repeated zero-delay expedited loops, and calls `srcu_reschedule()` if the grace period still needs work. `srcu_advance_state()` serializes with `srcu_gp_mutex`, starts an idle grace period if needed, waits for the first reader-counter index to drain, flips `srcu_ctrp`, waits for the second index to drain, and then calls `srcu_gp_end()`.

`srcu_gp_end()` marks the sequence complete, updates expedited-needed state, schedules callbacks whose grace periods completed, periodically normalizes per-CPU needed sequence numbers to avoid wrap hazards, starts a following grace period if already requested, and advances any pending small-to-big transition. Callback invocation is done by per-CPU `srcu_invoke_callbacks()` workers, which extract ready callbacks from `rcu_segcblist`, invoke them with bottom halves disabled, and reschedule if more callbacks are ready.

Synchronous waits (`synchronize_srcu*()`) use the same callback path with a stack `rcu_synchronize` completion. Barriers enqueue special callbacks on all queues that already contain callbacks and wait for their completion count to reach zero. Module notifiers allocate per-CPU data for global SRCU structures in arriving modules and clean them up on module unload.

## Dependencies

This file depends heavily on Linux RCU internals and kernel concurrency primitives:

- `rcu.h` for RCU sequence helpers, grace-period workqueue symbols, CPU-state helpers, boot tests, and lock wrappers.
- `rcu_segcblist.h` for segmented callback list enqueue, advance, accelerate, entrain, extract, and length accounting.
- Core kernel APIs for `percpu`, `mutex`, raw spinlocks, timers, delayed work, irq work, completions, module notifiers, lockdep, barriers, `jiffies`, `ktime_get_mono_fast_ns()`, and CPU topology iteration.
- Public SRCU definitions from `<linux/srcu.h>`, including reader flavors, static SRCU setup, and state constants.

## Integration Points

- Exported symbols are used by SRCU clients across the kernel: `call_srcu()`, `synchronize_srcu()`, `synchronize_srcu_expedited()`, polling APIs, barriers, initialization/cleanup APIs, and torture helpers.
- `srcu_init()` is called during RCU initialization after workqueues/timers exist. It decides sizing policy and drains early-boot SRCU work accumulated on `srcu_boot_list`.
- `early_initcall(srcu_bootup_announce)` reports non-default SRCU timing/sizing parameters.
- `late_initcall(init_srcu_module_notifier)` registers a module notifier so static SRCU domains in modules get per-CPU data.
- Callback and grace-period work runs on `rcu_gp_wq`; expedited starts can be kicked through irq work to avoid lock-order problems with runqueue locks and instrumentation.
- The file shares grace-period/polling semantics with generic RCU APIs and uses `synchronize_rcu()` or `synchronize_rcu_expedited()` for SRCU-fast reader flavor ordering.

## Risks

- Memory-ordering correctness is fragile. Reader barriers (`B`/`C`), updater barriers around counter scans/flips, and completion barriers in polling/synchronous APIs are part of the correctness proof.
- Sequence-number wrap is explicitly managed but still risky on long stalls or 32-bit systems; `counter_wrap_check` normalization and temporary NMI-safe read locks reduce that risk.
- Static SRCU first-use initialization is race-sensitive and relies on release/acquire checks of `srcu_gp_seq_needed` plus the compile-time initialized lock.
- Small-to-big transition must not expose a partially initialized combining tree; callers test `srcu_size_state` thresholds before traversing nodes.
- Callback acceleration ordering in `srcu_gp_start_if_needed()` is subtle. Taking the sequence snapshot before list advancement prevents callbacks from being stranded in `RCU_NEXT_TAIL`.
- Cleanup intentionally leaks structures on active readers, active callbacks, or impossible zero-delay states rather than freeing live state. Callers must use `srcu_barrier()` and stop updates before cleanup.
- Expedited no-delay loops can consume CPU if not throttled by `srcu_max_nodelay_phase` and `srcu_max_nodelay`.

## Test/Build Signals

- Build coverage is controlled by configuration symbols such as `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_NEED_SRCU_NMI_SAFE`, and `CONFIG_MODULES`.
- Runtime diagnostics include `WARN_ON_ONCE()` checks for state-machine invariants, mixed reader flavors, active cleanup, callback-list misuse, and sequence-state mismatches.
- Torture hooks `srcutorture_get_gp_data()` and `srcu_torture_stats_print()` expose grace-period sequence, sizing state, per-CPU reader deltas, and callback presence.
- Boot logs from `srcu_bootup_announce()` and `srcu_init()` report non-default timing and sizing decisions, which are useful validation signals for parameterized tests.
- RCU callback debug helpers (`debug_rcu_head_queue()`, `debug_rcu_head_unqueue()`, `debug_rcu_head_callback()`) help catch duplicate callback use and callback lifecycle errors.
