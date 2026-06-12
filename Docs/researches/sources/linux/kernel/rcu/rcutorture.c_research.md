# Research: sources/linux/kernel/rcu/rcutorture.c

## Purpose
`rcutorture.c` is the RCU torture-test module. It stress-tests multiple RCU implementations and API families by running reader, writer, callback, barrier, hotplug/offload, stall, priority-boosting, forward-progress, and lockdep scenarios under configurable module parameters.

## Important APIs/Data Structures
- `struct rcu_torture_ops` is the central flavor abstraction. It supplies read-side primitives, grace-period waits, polling APIs, callback enqueue/barrier functions, stats hooks, stall/boost support, and feature flags for each torture type.
- `struct rcu_torture` is the test object passed through a grace-period pipeline. `rtort_pipe_count` records how many grace periods have elapsed while readers may still hold references.
- `struct rcu_torture_reader_check` supports cross-reader memory-ordering checks by assigning one reader to verify another reader's loop counter after a grace period.
- `struct rt_read_seg` and `struct rcu_torture_one_read_state` record nested/extended reader states, timing, CPU, and grace-period sequence diagnostics for failures or close calls.
- Flavor tables include `rcu_ops`, `rcu_busted_ops`, `srcu_ops`, `srcud_ops`, `busted_srcud_ops`, `trivial_ops`, optional trivial-preempt ops, and optional Tasks RCU variants.
- Major kthreads include `rcu_torture_writer`, `rcu_torture_reader`, `rcu_torture_fakewriter`, `rcu_torture_stats`, `rcu_torture_fqs`, `rcu_torture_stall`, `rcu_torture_fwd_prog`, barrier callback threads, read-exit threads, preemption threads, NOCB toggle threads, and SRCU up/down reader threads.

## Control Flow
Module load enters `rcu_torture_init()`. It selects `cur_ops` from `torture_type`, validates incompatible parameters, initializes the selected flavor, prints starting grace-period state, resets global counters and the fixed `rcu_tortures[]` freelist, computes enabled writer grace-period modes with `rcu_torture_write_types()`, and starts the requested kthreads and torture helpers.

The main writer loop repeatedly allocates a new `struct rcu_torture`, publishes it through `rcu_assign_pointer(rcu_torture_current, rp)`, and retires the old object through a randomly selected update-side primitive: asynchronous callback, synchronous normal or expedited wait, conditional wait, full-state wait, or polled grace period. Callback completion advances each retired object through the pipe until it can safely return to the freelist.

Reader kthreads and optional timer readers repeatedly enter generated reader states. `rcutorture_one_extend()` composes nested protection from RCU read locks, BH disable, IRQ disable, preemption disable, sched-RCU locks, and SRCU up/down variants when supported. Readers dereference `rcu_torture_current`, verify pipeline state, perform memory-ordering checks, and record diagnostics if an object appears too old or a grace-period cookie completes too early.

Auxiliary flows add stress around the core loop: fake writers exercise update APIs without object replacement, FQS threads call force-quiescent-state hooks, barrier tests enqueue callbacks across CPUs and verify `cb_barrier()`, forward-progress threads flood callbacks and tight reader loops, stall threads intentionally trigger stall paths, and boost/hotplug/NOCB/read-exit tests cover configuration-specific behavior. Module exit runs `rcu_torture_cleanup()`, stops all kthreads, invokes callback barriers and flavor cleanup, dumps final stats, and reports success/failure based on error counters.

## Dependencies
- RCU core APIs from `linux/rcupdate.h`, `linux/rcupdate_wait.h`, `linux/rcu_notifier.h`, `linux/rcupdate_trace.h`, and private `"rcu.h"`.
- SRCU APIs from `linux/srcu.h`, including normal, dynamic, fast, NMI-safe, and up/down forms when built.
- Torture framework helpers from `linux/torture.h` for module lifecycle, randomization, kthread creation, shutdown, CPU hotplug/on-off testing, shuffling, and stutter control.
- Kernel concurrency primitives: atomics, spinlocks, mutexes, rwsems, hrtimers, timers, wait queues, completions, per-CPU variables, notifier chains, CPU hotplug, scheduler priority control, and tick dependencies.
- Build-time feature gates such as `CONFIG_RCU_TRACE`, `CONFIG_RCU_BOOST`, `CONFIG_RCU_NOCB_CPU`, `CONFIG_TASKS_RCU`, `CONFIG_TASKS_TRACE_RCU`, `CONFIG_TRIVIAL_PREEMPT_RCU`, `CONFIG_DEBUG_OBJECTS_RCU_HEAD`, and torture logging options.

## Integration Points
- Exposed as an RCU torture kernel module via `module_init(rcu_torture_init)` and `module_exit(rcu_torture_cleanup)`.
- Configured by many `torture_param()` and `module_param()` values, especially `torture_type`, reader/writer counts, grace-period mode toggles, stall controls, barrier controls, forward-progress controls, SRCU reader flavor, and shutdown timing.
- Uses kernel logs as its primary result channel. `rcu_torture_print_module_parms()`, stats printing, warning counters, trace dumps, and end-test `SUCCESS`, `FAILURE`, or `RCU_HOTPLUG` messages are the observable outputs.
- Integrates directly with RCU internals through optional hooks such as grace-period sequence gathering, slow-GP registration, GP wrap-lag control, boost failure checks, NOCB CPU offload toggles, stall notifiers, and GP kthread diagnostics.

## Risks
- The file intentionally creates abusive scenarios: CPU stalls, callback floods, duplicate callback debug-object tests, priority manipulation, lockdep deadlock tests, and deliberately broken `busted` flavors. These paths can produce expected warnings or hangs when misconfigured.
- Much of the harness relies on `cur_ops` capability flags matching the selected flavor. A missing or mismatched operation can silently disable a test, warn, or leave a weak run that exercises little.
- Complex reader-state transitions have architecture and configuration sensitivities, especially around IRQ/BH/preemption ordering, PREEMPT_RT, SRCU up/down readers, NMI-safe readers, and timer-context callbacks.
- Cleanup correctness depends on stopping many cooperating kthreads and draining callbacks with `cb_barrier()`. Failure to drain can leave callbacks or test objects visible to later runs.
- Parameter combinations can conflict, such as forward-progress tests with CPU-stall or NOCB/preemption tests, or NOCB toggling without the correct RCU flavor and config.

## Test/Build Signals
- Builds when `CONFIG_RCU_TORTURE_TEST` and the selected optional RCU flavors/configs provide the referenced APIs.
- Successful initialization prints the selected torture type, parameters, and start grace-period state.
- Runtime health is indicated by stable stats output, progressing grace-period/callback counters, and absence of increments to `n_rcu_torture_error`, memory-ordering failures, barrier errors, or unexpected pipe-count warnings.
- Cleanup prints end-test grace-period state, final stats, possible reader-segment diagnostics, mem-dump object diagnostics, and an end-test status line.
- Expected negative-test signals include warnings from `torture_type=busted`, `busted_srcud`, duplicate callback debug-object tests, configured CPU-stall tests, and explicit SRCU lockdep deadlock scenarios.
