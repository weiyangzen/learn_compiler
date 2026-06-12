# Research: sources/linux/kernel/cpu.c

## Purpose
This file implements generic CPU lifecycle management: CPU hotplug state transitions, CPU online/offline APIs, suspend-time CPU freeze/thaw, SMT control, CPU mask initialization, and global CPU mitigation command-line handling. It is the main state-machine coordinator for bringing CPUs up and down safely across scheduler, RCU, timers, workqueues, IRQ affinity, and architecture hooks.

## Important APIs and Data Structures
- `struct cpuhp_cpu_state` is per-CPU hotplug state: current/target states, rollback tracking, AP thread control, completion objects, and synchronization state.
- `struct cpuhp_step` describes each hotplug state with startup/teardown callbacks, multi-instance lists, and `cant_stop` metadata.
- Public locking APIs include `cpus_read_lock()`, `cpus_read_unlock()`, `cpus_write_lock()`, `cpu_maps_update_begin()`, and `cpu_maps_update_done()`.
- CPU device APIs include `cpu_device_up()`, `cpu_device_down()`, `add_cpu()`, `remove_cpu()`, and `bringup_hibernate_cpu()`.
- Dynamic hotplug registration APIs include `__cpuhp_setup_state*()`, `__cpuhp_remove_state*()`, `__cpuhp_state_add_instance*()`, and `__cpuhp_state_remove_instance()`.
- SMT APIs include `cpu_smt_disable()`, `cpu_smt_set_num_threads()`, `cpuhp_smt_disable()`, `cpuhp_smt_enable()`, and sysfs `smt/control`.

## Control Flow
CPU bringup starts in `cpu_up()`, validates possible/node/SMT policy, serializes with `cpu_add_remove_lock`, and runs `_cpu_up()`. `_cpu_up()` prepares the idle task for offline CPUs, sets a target state, runs boot-processor callbacks up to `CPUHP_BRINGUP_CPU`, and then delegates AP states to the per-CPU `cpuhp/%u` hotplug thread. The AP reports startup through `notify_cpu_starting()` and `cpuhp_online_idle()`.

CPU teardown starts in `cpu_down()`, enters `_cpu_down()`, blocks unsafe topologies, moves AP-owned states down through the hotplug thread, then uses `takedown_cpu()` and `stop_machine_cpuslocked()` to disable the CPU. The dying CPU reports `CPUHP_AP_IDLE_DEAD`, RCU callbacks migrate away, and architecture cleanup hooks complete the shutdown. Failures roll back through `cpuhp_reset_state()` and reverse callback ranges where possible.

Dynamic state registration installs callbacks under `cpuhp_state_mutex`, optionally invokes startup callbacks for CPUs already beyond the state, and rolls back on failure. Multi-instance states maintain an hlist and can invoke a single node on add/remove or all nodes during normal transitions.

## Dependencies
This file integrates with scheduler hotplug hooks, RCU tree hooks, timers/hrtimers, workqueues, smpboot threads, stop-machine, IRQ sparse locks and affinity, perf, watchdog, random, cpuset/housekeeping isolation, suspend/hibernate notifiers, sysfs device core, topology/SMT helpers, and architecture hooks such as `__cpu_up()`, `__cpu_disable()`, `__cpu_die()`, and `arch_smt_update()`.

## Integration Points
The `cpuhp_hp_states[]` table is the contract for generic and subsystem hotplug sequencing. Other subsystems register additional states through the exported cpuhp setup APIs. Sysfs exposes per-CPU `hotplug/state`, `target`, and `fail`, plus root `hotplug/states` and `smt/control` when configured. Suspend uses `freeze_secondary_cpus()` and `thaw_secondary_cpus()`. Kexec/reboot uses `smp_shutdown_nonboot_cpus()`.

## Risks
The main risk is state-machine imbalance across BP and AP execution contexts. Atomic STARTING/DYING states must not fail, teardown callbacks are generally assumed non-failing, and incorrect rollback can leave CPUs partially online or unavailable. Lock ordering among `cpu_add_remove_lock`, CPU hotplug rwsem, `cpuhp_state_mutex`, device hotplug locking, and IRQ sparse locking is critical. SMT policy changes manually update device offline state while holding CPU maps locking, so sysfs/device races need care.

## Test and Build Signals
Build signals come from many config combinations: `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU`, `CONFIG_HOTPLUG_SMT`, `CONFIG_HOTPLUG_PARALLEL`, `CONFIG_PM_SLEEP_SMP`, `CONFIG_SYSFS`, and `CONFIG_CPU_MITIGATIONS`. Runtime validation includes CPU online/offline sysfs operations, `hotplug/fail` injection for non-atomic states, suspend/resume CPU freeze/thaw, SMT control writes, lockdep, cpuhp tracepoints, and architecture hotplug tests.
