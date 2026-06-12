# Research: sources/linux/kernel/rcu/tiny.c

## Purpose

`tiny.c` implements Tiny RCU, the small uniprocessor-oriented RCU backend. It provides a minimal callback queue, grace-period counter, quiescent-state handling, synchronous and polling APIs, barrier support, torture-test sequence reporting, and boot initialization.

Because Tiny RCU targets a single-CPU environment, a legal `synchronize_rcu()` call is itself a quiescent state, and queued callbacks become eligible after any quiescent state rather than needing a tree of per-CPU state.

## Important APIs/Data Structures

- `struct rcu_ctrlblk` is the global Tiny RCU control block:
  - `rcucblist` points to the head of queued callbacks.
  - `donetail` points to the list position separating callbacks ready to invoke from newer callbacks.
  - `curtail` points to the insertion tail.
  - `gp_seq` is the grace-period sequence/cookie counter.
- Public/exported APIs:
  - `rcu_barrier()` waits for all pending callbacks by delegating to `wait_rcu_gp(call_rcu_hurry)`.
  - `rcu_qs()` records a quiescent state, advances ready callbacks, raises `RCU_SOFTIRQ`, and increments `gp_seq`.
  - `rcu_sched_clock_irq()` observes user-mode ticks as quiescent states and requests reschedule if callbacks are pending in kernel context.
  - `synchronize_rcu()` validates context, increments the sequence, and returns.
  - `call_rcu()` enqueues a callback.
  - `get_completed_synchronize_rcu_full()`, `get_state_synchronize_rcu()`, `start_poll_synchronize_rcu()`, and `poll_state_synchronize_rcu()` implement polling/cookie support.
  - `rcutorture_gather_gp_seqs()` and `rcutorture_format_gp_seqs()` are available under `CONFIG_RCU_TORTURE_TEST`.
  - `rcu_init()` registers the softirq handler and initializes early RCU/Tasks RCU support.
- Internal helper:
  - `rcu_process_callbacks()` is the `RCU_SOFTIRQ` handler that detaches ready callbacks and invokes them.
  - `rcu_reclaim_tiny()` invokes one callback with callback debug/trace hooks.

## Control Flow

Callbacks are queued by `call_rcu()`. The function checks for double queueing with `debug_rcu_head_queue()`, initializes `head->func` and `head->next`, appends the callback at `curtail` with interrupts disabled, and reschedules CPU 0 if the current task is idle so that a quiescent state can happen.

`rcu_qs()` is called when Tiny RCU observes a quiescent state. With interrupts disabled, it moves `donetail` up to `curtail` when there are pending callbacks, raises `RCU_SOFTIRQ`, increments `gp_seq` by two, and restores interrupts. The `donetail` move makes all callbacks queued before the quiescent state eligible for invocation.

`rcu_process_callbacks()` runs from softirq context. It detaches the ready prefix of `rcucblist` into a local list, repairs `curtail` and `donetail` if the whole queue was detached, then iterates the local list and invokes each callback through `rcu_reclaim_tiny()`.

`synchronize_rcu()` warns if called from an RCU read-side critical section, disables preemption, advances `gp_seq`, and reenables preemption. On this UP Tiny RCU model, the legal call context already implies a quiescent state, so no callback wait is required.

Polling APIs use `gp_seq` as the cookie. `start_poll_synchronize_rcu()` returns the current sequence and forces scheduling if called from idle. `poll_state_synchronize_rcu()` succeeds if the cookie is the completed sentinel or if `gp_seq` has changed.

`rcu_init()` registers `rcu_process_callbacks()` as the `RCU_SOFTIRQ` handler, runs early RCU boot tests, and initializes Tasks RCU callback lists via `tasks_cblist_init_generic()`.

## Dependencies

- `rcu.h` supplies internal RCU helpers, callback maps, early boot tests, and Tasks RCU initialization.
- The file uses kernel softirq, interrupt, scheduler, preemption, debug, tracing, export, and memory-ordering helpers.
- `wait_rcu_gp()`, `call_rcu_hurry()`, and `rcupdate_wait` support barrier semantics.
- Torture support is conditional on `CONFIG_RCU_TORTURE_TEST`.

## Integration Points

- `open_softirq(RCU_SOFTIRQ, rcu_process_callbacks)` connects Tiny RCU callback execution to the kernel softirq mechanism.
- Scheduler-clock integration is through `rcu_sched_clock_irq()`, which treats user ticks as quiescent states and requests rescheduling when kernel-mode callbacks are waiting.
- Callback users use the same public RCU APIs (`call_rcu()`, `synchronize_rcu()`, barrier and polling functions) as other RCU backends, but this implementation satisfies them with the Tiny RCU control block.
- `tasks_cblist_init_generic()` links Tiny RCU boot initialization with task-based RCU callback-list setup.
- Debug/tracing integration uses `debug_rcu_head_queue()`, `debug_rcu_head_unqueue()`, `debug_rcu_head_callback()`, `trace_rcu_invoke_callback()`, and lockdep callback maps.

## Risks

- The implementation assumes the Tiny RCU execution model. Porting assumptions to SMP would be incorrect because there is only one global callback list and no per-CPU grace-period tracking.
- `synchronize_rcu()` relies on the rule that it is illegal inside an RCU read-side critical section. Violations are reported by lockdep warnings but would break the quiescent-state shortcut.
- Callback queue manipulation is protected with local interrupt disabling; any future path that mutates the queue without that protection can corrupt `donetail`/`curtail`.
- Double-calling `call_rcu()` on the same `rcu_head` is detected and reported, but the callback is dropped from the second enqueue path.
- Idle handling is important: callbacks can stall if idle execution is not forced to reschedule and report a quiescent state.
- Polling cookies are simple sequence values; wrap is possible in very long-running or torture-style workloads, though the sequence is unsigned long here.

## Test/Build Signals

- `rcu_early_boot_tests()` runs during `rcu_init()`.
- `CONFIG_RCU_TORTURE_TEST` enables `rcutorture_gather_gp_seqs()` and `rcutorture_format_gp_seqs()`, which expose the low 16 bits of `gp_seq`.
- `debug_rcu_head_queue()` and the `doublefrees` counter report repeated callback enqueue attempts, including object dumps for early occurrences.
- Lockdep warnings in `synchronize_rcu()` detect illegal calls from RCU read-side critical sections.
- Softirq registration and callback invocation can be validated by queueing callbacks, forcing `rcu_qs()`, and observing `RCU_SOFTIRQ` processing.
