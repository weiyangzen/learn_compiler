# Research: sources/linux/kernel/torture.c

## Purpose

`torture.c` provides common infrastructure for in-kernel torture tests. Client torture modules use it for randomized sleeps, CPU hotplug churn, task shuffling, timed shutdown, stuttered workload pauses, lifecycle serialization, and kthread creation/cleanup.

## Important APIs/Data Structures

- Module parameters: `disable_onoff_at_boot`, `ftrace_dump_at_shutdown`, `verbose_sleep_frequency`, `verbose_sleep_duration`, and `random_shuffle`.
- Lifecycle state: `torture_type`, `verbose`, `fullstop`, `fullstop_mutex`, and `torture_init_jiffies`.
- Timeout helpers: `torture_hrtimeout_ns()`, `_us()`, `_ms()`, `_jiffies()`, and `_s()`.
- CPU hotplug helpers under `CONFIG_HOTPLUG_CPU`: `torture_num_online_cpus()`, `torture_offline()`, `torture_online()`, `torture_onoff_init()`, `torture_onoff_stats()`, and `torture_onoff_failures()`.
- Randomness: `struct torture_random_state` from `<linux/torture.h>` and `torture_random()`.
- Shuffling: `struct shuffle_task`, `torture_shuffle_task_register()`, `torture_shuffle_init()`, and cleanup helpers.
- Shutdown/stutter: `torture_shutdown_absorb()`, `torture_shutdown_init()`, `stutter_wait()`, and `torture_stutter_init()`.
- Lifecycle/kthread APIs: `torture_init_begin()`, `torture_init_end()`, `torture_cleanup_begin()`, `torture_cleanup_end()`, `torture_must_stop()`, `torture_must_stop_irq()`, `torture_kthread_stopping()`, `_torture_create_kthread()`, and `_torture_stop_kthread()`.

## Control Flow

Client modules call `torture_init_begin()` before their setup. It serializes through `fullstop_mutex`, refuses a second concurrent torture test, records the type and verbosity, marks the run active, stores initial jiffies, and prints module parameters. `torture_init_end()` unlocks initialization and registers a reboot notifier.

Timeout helpers set the current task to `TASK_IDLE` and call high-resolution scheduler timeout APIs with optional pseudo-random fuzz. They are used throughout worker loops to avoid fixed timer-wheel synchronization.

If CPU hotplug testing is enabled by `torture_onoff_init()`, a `torture_onoff` kthread brings all CPUs online, waits for holdoff and boot completion, then randomly offlines or onlines hotpluggable CPUs until stop is requested. Attempts, successes, min/max, and sum durations are tracked.

`torture_shuffle_init()` starts a shuffler kthread. It periodically chooses one CPU to leave idle, updates registered torture task CPU masks, and optionally randomizes which tasks are moved. `_torture_create_kthread()` automatically registers new torture kthreads for shuffling.

`torture_shutdown_init()` can start a shutdown kthread that waits until an absolute deadline and then either runs a caller cleanup hook or powers off the system. The reboot notifier moves `fullstop` to shutdown state so other threads park in `torture_shutdown_absorb()`.

`torture_stutter_init()` starts a kthread that periodically sets an absolute pause deadline. Worker threads that call `stutter_wait()` sleep through that interval and then resume, creating load/no-load transitions.

Cleanup begins with `torture_cleanup_begin()`. It detects concurrent shutdown, changes `fullstop` to rmmod, stops common shutdown/shuffle/stutter/onoff kthreads, and returns whether cleanup should abort because shutdown owns teardown. `torture_cleanup_end()` clears `torture_type`.

## Dependencies

- Generic kernel facilities: kthreads, completions, scheduler timeouts, hrtimers, CPU masks, CPU hotplug, reboot notifiers, freezer support, module parameters, slab allocation, trace clock, and ktime.
- RCU torture internals via `"rcu/rcu.h"` for `rcu_inkernel_boot_has_ended()` and `rcu_ftrace_dump()`.
- Public torture definitions and macros from `<linux/torture.h>`, including verbose output macros and random-state definitions.
- Optional CPU hotplug support is compiled under `CONFIG_HOTPLUG_CPU`.

## Integration Points

- RCU and other torture modules call these exported GPL symbols instead of open-coding common stress machinery.
- CPU hotplug integration uses `add_cpu()`, `remove_cpu()`, `cpu_is_hotpluggable()`, and online CPU masks.
- Scheduler and CPU affinity integration uses `kthread_create()`, `wake_up_process()`, `kthread_stop()`, and `set_cpus_allowed_ptr()`.
- Shutdown integration uses the reboot notifier chain and `kernel_power_off()`.
- Ftrace integration can dump all trace data at shutdown when requested.

## Risks

- Only one torture test may run at a time. Missing `torture_cleanup_end()` leaves `torture_type` set and blocks future tests.
- Concurrent rmmod and system shutdown is explicitly illegal and handled by warning plus parking behavior.
- Kthreads must not return before `kthread_should_stop()` is true; `torture_kthread_stopping()` enforces this convention.
- CPU hotplug tests can perturb global system state and must never offline the last CPU.
- Shuffle cleanup frees `shuffle_tmp_mask` only when the shuffler exists; callers should use the provided cleanup sequence.
- The random generator is fast and crude, suitable for stress desynchronization rather than cryptographic or statistically strong randomness.

## Test/Build Signals

- Build variants should cover `CONFIG_HOTPLUG_CPU=y` and disabled hotplug stubs.
- Runtime logs include `TORTURE_FLAG` messages for lifecycle, hotplug operations, shuffling, shutdown, and stutter workers.
- `torture_onoff_stats()` and `torture_onoff_failures()` report CPU hotplug success/failure signals.
- `WARN_ON_ONCE()` detects invalid CPU counts, null task registration, allocation failures, and kthread lifecycle issues.
- Client torture modules validate this file indirectly by creating kthreads, stuttering workers, shuffling affinities, and cleaning up without shutdown/rmmod races.
