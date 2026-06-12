# Research: sources/linux/kernel/time/timer_migration.c

## Purpose

`timer_migration.c` implements the SMP/NO_HZ timer migration engine. It lets active CPUs handle migratable timer expiries for idle CPUs through a hierarchy of timer-migration groups, reducing idle CPU wakeups while preserving expiry ordering.

The file builds and maintains the hierarchy, tracks active versus idle children, selects one migrator per group, queues each idle CPU or idle child group's next global timer, expires remote timers when required, and integrates CPU hotplug plus isolation policy.

## Important APIs/Data Structures

- Public hooks exported through `timer_migration.h`: `tmigr_handle_remote()`, `tmigr_requires_handle_remote()`, `tmigr_cpu_activate()`, `tmigr_cpu_deactivate()`, `tmigr_cpu_new_timer()`, and `tmigr_quick_check()`.
- `struct tmigr_cpu` is per CPU state: `available`, `idle`, `remote`, parent `tmgroup`, `groupmask`, cached `wakeup`, and `cpuevt`.
- `struct tmigr_group` is each hierarchy node: raw lock, parent pointer, group event, `next_expiry`, child event `timerqueue`, atomic `migr_state`, topology/setup fields, and list linkage.
- `union tmigr_state` packs `active`, `migrator`, and `seq` into one atomic word. The sequence field prevents stale child-to-parent propagation from overwriting newer state.
- `struct tmigr_walk` carries traversal state: next expiry, top-level first expiry, event pointer, child mask, remote-expiry flag, jiffies/monotonic timestamps, and check result.
- Global setup state includes `tmigr_level_list`, `tmigr_hierarchy_levels`, `tmigr_crossnode_level`, `tmigr_root`, per-CPU `tmigr_cpu`, `tmigr_available_cpumask`, and `tmigr_exclude_isolated`.

## Control Flow

Early boot calls `tmigr_init()` via `early_initcall()`. It skips UP systems, allocates the available CPU mask, estimates hierarchy depth from possible CPUs and NUMA nodes, initializes per-level lists, and registers CPU hotplug callbacks for prepare and online/offline transitions.

`tmigr_cpu_prepare()` initializes per-CPU locks and event nodes, then `tmigr_add_cpu()` creates or reuses groups. `tmigr_setup_groups()` allocates groups, connects children to parents with release ordering, handles root changes, and can propagate active state from an old root to a new root.

When a CPU exits idle, `tmigr_cpu_activate()` clears the CPU idle state, marks its CPU event ignored, resets the wakeup cache, and walks upward with `tmigr_active_up()`. That helper atomically adds the child active bit, assigns a migrator if none exists, increments the sequence, and stops when no parent-visible state change is needed.

When a CPU enters idle, `tmigr_cpu_deactivate()` calls `__tmigr_cpu_deactivate()`, which clears the CPU event's ignore bit if a global timer exists and walks upward through `tmigr_inactive_up()`. That helper removes inactive child bits, hands migrator duty to another active child or to `TMIGR_NONE`, updates group timerqueues through `tmigr_update_events()`, and returns the first expiry that the last idle CPU must program locally.

Idle CPUs that receive a new earlier global timer call `tmigr_cpu_new_timer()`. If the CPU event changed, `tmigr_new_timer()` queues the new CPU event into ancestor timerqueues and returns a top-level first expiry when the whole hierarchy is idle.

Active migrators call `tmigr_requires_handle_remote()` with interrupts disabled as a fast test. If an active CPU is the relevant migrator, it walks upward checking `next_expiry`; if an idle CPU has a cached `wakeup` due, it requests handling.

`tmigr_handle_remote()` runs from timer softirq context. It captures time, walks groups with `tmigr_handle_remote_up()`, dequeues expired group events, calls `tmigr_handle_remote_cpu()` for the target CPU, then updates the current CPU's cached wakeup. Remote CPU handling sets `tmc->remote`, optionally calls `timer_expire_remote()`, locks remote timer bases to fetch the next timer, and walks the hierarchy again so processed events are removed or requeued.

Late boot enables isolation handling through `tmigr_init_isolation()`. `tmigr_isolated_exclude_cpumask()` uses per-CPU work to add or remove online isolated CPUs from the hierarchy while respecting housekeeping and tick hotplug constraints.

## Dependencies

- Internal headers: `timer_migration.h` and `tick-internal.h`.
- Timer code: `timerqueue`, `timer_expire_remote()`, `fetch_next_timer_interrupt_remote()`, `timer_lock_remote_bases()`, `timer_base_is_idle()`, and `get_jiffies_update()`.
- CPU lifecycle and topology: cpuhotplug states `CPUHP_TMIGR_PREPARE` and `CPUHP_AP_TMIGR_ONLINE`, CPU masks, NUMA node helpers, and `work_on_cpu()`.
- Isolation policy: `housekeeping_cpu()`, `housekeeping_cpumask()`, `HK_TYPE_DOMAIN`, `HK_TYPE_KERNEL_NOISE`, and `tick_nohz_cpu_hotpluggable()`.
- Synchronization primitives: raw spinlocks, mutexes, atomic cmpxchg/fetch operations, static keys, release/acquire ordering, RCU-safe pointer reads by convention through stable hierarchy lifetime.
- Tracepoints from `trace/events/timer_migration.h` and `trace/events/ipi.h`.

## Integration Points

- The timer idle path calls `tmigr_cpu_deactivate()`, `tmigr_cpu_new_timer()`, and `tmigr_quick_check()` when deciding which local hardware timer to program.
- Idle exit calls `tmigr_cpu_activate()` from `timer_clear_idle()` with interrupts disabled.
- The timer softirq path calls `tmigr_requires_handle_remote()` and `tmigr_handle_remote()` to expire timers owned by idle CPUs.
- CPU hotplug callbacks create hierarchy nodes and mark CPUs available/unavailable without destroying empty groups.
- Cpuset or housekeeping isolation code can call `tmigr_isolated_exclude_cpumask()` to exclude domain-isolated CPUs from timer migration.

## Risks

- Group state is lockless and atomic; missing the sequence increment or using plain writes can resurrect stale active/migrator state.
- Lock ordering is strict: timer base locks precede timer-migration locks, and hierarchy locks are acquired bottom-up.
- `groupevt.ignore` and `cpuevt.ignore` are intentionally updated locklessly in some active paths. Incorrect changes can cause useless remote expiry or, worse, missed timer propagation.
- `next_expiry` is read locklessly on 64-bit but locked on 32-bit. New readers must preserve the consistency distinction.
- Top-level idle handling must return the earliest global event to an idle CPU; otherwise a completely idle system can miss a migratable timer.
- CPU isolation and hotplug paths must avoid removing the only usable tick/timekeeping migrator.

## Test/Build Signals

- Built only when the header exposes the real API under `CONFIG_SMP && CONFIG_NO_HZ_COMMON`; UP or non-NOHZ builds use stubs.
- `BUILD_BUG_ON_NOT_POWER_OF_2(TMIGR_CHILDREN_PER_GROUP)` validates the group fanout invariant.
- `pr_info()` logs hierarchy levels, children per group, and cross-node level at boot.
- Extensive `WARN_ON_ONCE()` checks cover invalid idle/active transitions, missing group masks, root invariants, impossible migrator state, and invalid setup ordering.
- Tracepoints in the file provide runtime signals for CPU active/idle, group setup, event updates, remote handling, and availability transitions.
