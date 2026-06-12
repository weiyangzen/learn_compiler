# Research: sources/linux/kernel/rcu/tasks.h

## Purpose

`tasks.h` contains the implementation for task-based RCU flavors. It is a header, but under the relevant configuration symbols it provides real data structures, callback queuing, grace-period kthreads, barriers, stall reporting, boot self-tests, and exported APIs for classic Tasks RCU and Rude Tasks RCU. It also maps Tasks Trace RCU onto SRCU-fast by defining and exporting a `DEFINE_SRCU_FAST()` domain.

Tasks RCU differs from normal RCU because its quiescent states are task/scheduler states such as voluntary context switch, idle, userspace execution, or forced scheduling activity, depending on the flavor. This makes it suitable for specialized tracing, text-patching, and hook-manipulation use cases.

## Important APIs/Data Structures

- `struct rcu_tasks_percpu` stores a per-CPU segmented callback list, lock, lazy timer, urgent grace-period counter, work item, irq work item, barrier callback head, blocked/exit task lists, CPU/index metadata, and a backpointer to the owning `struct rcu_tasks`.
- `struct rcu_tasks` stores the flavor-wide wait object, callback global lock, grace-period mutex, kthread pointer, grace-period sequence, stall/debug state, callback enqueue/dequeue scaling parameters, barrier state, flavor function pointers, names, and per-CPU callback arrays.
- `DEFINE_RCU_TASKS()` creates a flavor instance plus its per-CPU storage. This file uses it for:
  - `rcu_tasks` when `CONFIG_TASKS_RCU` is enabled.
  - `rcu_tasks_rude` when `CONFIG_TASKS_RUDE_RCU` is enabled.
- Generic callback/grace-period APIs:
  - `call_rcu_tasks_generic()` enqueues callbacks to the selected per-CPU queue.
  - `rcu_tasks_need_gpcb()` advances/accelerates callback lists and decides whether callbacks or a grace period are needed.
  - `rcu_tasks_one_gp()` waits for one grace period when needed, then invokes callbacks.
  - `rcu_tasks_kthread()` is the long-running per-flavor grace-period/callback kthread.
  - `synchronize_rcu_tasks_generic()` either uses the kthread path or performs a mid-boot grace period directly.
  - `rcu_barrier_tasks_generic()` waits for in-flight callbacks for a flavor.
- Classic Tasks RCU exported APIs:
  - `call_rcu_tasks()`
  - `synchronize_rcu_tasks()`
  - `rcu_barrier_tasks()`
  - `show_rcu_tasks_classic_gp_kthread()`
  - `rcu_tasks_torture_stats_print()`
  - `get_rcu_tasks_gp_kthread()`
  - `rcu_tasks_get_gp_data()`
  - `exit_tasks_rcu_start()` and `exit_tasks_rcu_finish()` protect the exit-path blind spot.
- Rude Tasks RCU exported APIs:
  - `synchronize_rcu_tasks_rude()`
  - `show_rcu_tasks_rude_gp_kthread()`
  - `rcu_tasks_rude_torture_stats_print()`
  - `get_rcu_tasks_rude_gp_kthread()`
  - `rcu_tasks_rude_get_gp_data()`
- Tasks Trace RCU:
  - `DEFINE_SRCU_FAST(rcu_tasks_trace_srcu_struct)` and export of `rcu_tasks_trace_srcu_struct` when `CONFIG_TASKS_TRACE_RCU` is enabled.

## Control Flow

During early RCU initialization, `tasks_cblist_init_generic()` initializes callback lists for configured flavors while interrupts are disabled and only one CPU is online. Later, `core_initcall(rcu_init_tasks_generic)` spawns the configured flavor kthreads and starts optional prove-RCU self-tests.

For callback enqueue, `call_rcu_tasks_generic()` chooses a queue based on the current CPU and `percpu_enqueue_shift`, locks the chosen `rcu_tasks_percpu`, initializes the list if needed, decides whether to wake the kthread immediately or leave the callback lazy, enqueues the callback, and possibly schedules irq work to wake the flavor kthread. It also observes lock contention and can expand from one callback queue to per-CPU queueing; later, `rcu_tasks_need_gpcb()` can collapse back toward CPU-0 queueing after callback pressure drops and a normal RCU grace period has elapsed.

The kthread runs `rcu_tasks_kthread()`. It initializes lazy timers and urgent flags, publishes `kthread_ptr`, then loops forever through `rcu_tasks_one_gp()`. That function waits until `rcu_tasks_need_gpcb()` reports callback/grace-period work, runs the flavor-specific `gp_func()` if a grace period is needed, advances `tasks_gp_seq`, and invokes ready callbacks through `rcu_tasks_invoke_cbs()`. Callback invocation fans out work over the per-CPU callback tree using `rtpcp_array` indexes, extracts done callbacks from `rcu_segcblist`, calls them with bottom halves disabled, updates lengths, and accelerates remaining callbacks.

Classic Tasks RCU uses `rcu_tasks_wait_gp()`, which delegates flavor details through function pointers. `rcu_tasks_pregp_step()` first calls `synchronize_rcu()` so scheduler state transitions that happen with interrupts disabled are visible. `rcu_tasks_pertask()` scans non-idle tasks, snapshots voluntary context-switch counts, pins holdouts with `get_task_struct()`, and adds them to a holdout list. `rcu_tasks_postscan()` also scans per-CPU exit lists so tasks removed from the global task list during `do_exit()` are not missed. The wait loop backs off its sleeps while `check_all_holdout_tasks()` removes tasks that have quiesced or reports stalls. `rcu_tasks_postgp()` finishes with another `synchronize_rcu()` to order scheduler and exit-path state.

`exit_tasks_rcu_start()` adds the exiting current task to a per-CPU exit list before the task can disappear from the task list. `exit_tasks_rcu_finish()` removes it once the exit path is non-preemptible and normal RCU can cover the remaining region.

Rude Tasks RCU uses the same generic callback engine but its grace-period wait is `rcu_tasks_rude_wait_gp()`, which calls `schedule_on_each_cpu()` with an empty work function to force context switches on online CPUs. `synchronize_rcu_tasks_rude()` only performs this wait when architecture/configuration gates allow it.

When `CONFIG_PROVE_RCU` is enabled, boot self-tests call the configured synchronize APIs and queue test callbacks, then verify callback completion through delayed work until success or timeout.

## Dependencies

- Generic support depends on `CONFIG_TASKS_RCU_GENERIC`; most implementation is compiled only under this guard.
- Callback lists use `rcu_segcblist.h` and shared RCU sequence helpers.
- Classic Tasks RCU depends on scheduler/task fields and helpers such as `for_each_process_thread()`, `task_cpu()`, `is_idle_task()`, `idle_task()`, `rcu_request_urgent_qs_task()`, voluntary context-switch counters, task holdout fields, and exit-list fields.
- The implementation uses rcuwait, raw spinlocks, mutexes, timers, workqueues, irq work, kthreads, completions, cpumasks, `jiffies`, `schedule_timeout_idle()`, and optional high-resolution timeout behavior on PREEMPT_RT.
- Rude Tasks RCU depends on `schedule_on_each_cpu()` and online CPU masks.
- Tasks Trace RCU depends on SRCU-fast definitions.

## Integration Points

- `tiny.c` calls `tasks_cblist_init_generic()` from `rcu_init()` for Tiny RCU builds, so Tasks RCU callback lists are initialized even in small configurations.
- Normal RCU APIs are used for ordering (`synchronize_rcu()`, `get_state_synchronize_rcu()`, `poll_state_synchronize_rcu()`) and for callback-queue shrink transitions.
- Exported APIs are consumed by tracing and other specialized kernel code needing task-based quiescent states.
- Diagnostic exports feed rcutorture and stall reporting: `show_rcu_tasks_*_gp_kthread()`, torture stats print functions, and grace-period data getters.
- `exit_tasks_rcu_start()` and `exit_tasks_rcu_finish()` integrate directly with task exit paths to close the task-list scan blind spot.
- Module parameters tune stall timeouts, callback enqueue limits, contention/collapse thresholds, lazy callback timing, and stall-info reporting cadence.

## Risks

- The generic callback queue scaling logic is concurrency-sensitive. It relies on RCU read-side protection in enqueue paths and a two-stage enqueue/dequeue limit transition to avoid losing callbacks while collapsing queues.
- Lazy callback handling can delay callback execution; urgent counters and timers must wake the kthread when synchronous waits or callback pressure require a real grace period.
- Classic Tasks RCU can have long grace periods because it waits for task-level quiescent states, so stall reporting and holdout scanning must avoid both false completion and excessive CPU burn.
- Exit-path handling is subtle. Missing an exiting task between task-list removal and final non-preemptible exit could break grace-period guarantees.
- Task holdout list entries require balanced `get_task_struct()`/`put_task_struct()`; failure to remove a holdout leaks references and prolongs grace periods.
- The Rude flavor intentionally causes system-wide scheduling work and is gated because it is disruptive and specialized.
- Many APIs are config-conditional. Callers and diagnostics must match build configuration, especially around `CONFIG_TINY_RCU`, `CONFIG_TASKS_RCU`, `CONFIG_TASKS_RUDE_RCU`, `CONFIG_TASKS_TRACE_RCU`, and `CONFIG_PROVE_RCU`.

## Test/Build Signals

- `CONFIG_PROVE_RCU` enables boot self-tests for `call_rcu_tasks()`, `synchronize_rcu_tasks()`, `synchronize_rcu_tasks_rude()`, and Tasks Trace RCU where configured. Failures are reported by `rcu_tasks_verify_self_tests()`.
- `WARN_ON_ONCE()` and `WARN_ON()` checks catch missing callback-list initialization, invalid CPU choices, unexpected callback queues during collapse, bad exit-list state, kthread creation failure, and other invariants.
- Stall reports include grace-period age, state names, holdout tasks, voluntary context-switch counts, idle/nohz state, and scheduler task dumps.
- Torture/stat APIs report callback counts, barrier sequence/counts, enqueue/dequeue limits, grace-period sequence, and kthread state.
- Boot logs from `rcu_tasks_bootup_oddness()` and `cblist_init_generic()` report enabled flavors and callback queue scaling decisions.
