# Research: sources/linux/drivers/cpufreq/cpufreq.c

## Purpose
This file is the CPUFreq core. It owns global driver registration, governor registration, per-policy lifetime management, sysfs exposure, hotplug integration, transition notification, suspend/resume coordination, boost toggling, and the helper entry points that platform drivers and governors consume.

## Important APIs/Data Structures
- `struct cpufreq_policy` is the central runtime object. The core allocates it in `cpufreq_policy_alloc()`, fills frequency/QoS/governor state, exposes it through sysfs, and frees it in `cpufreq_policy_free()`.
- Global state includes `cpufreq_driver`, `cpufreq_policy_list`, `cpufreq_governor_list`, `cpufreq_global_kobject`, the per-CPU `cpufreq_cpu_data`, and notifier chains for policy and transition events.
- Exported helpers include `cpufreq_cpu_get()/put()`, `cpufreq_generic_init()`, `cpufreq_generic_get()`, `cpufreq_freq_transition_begin()/end()`, `cpufreq_driver_target()`, `cpufreq_driver_fast_switch()`, `cpufreq_update_policy()`, `cpufreq_update_limits()`, `cpufreq_register_driver()`, and governor registration helpers.
- Frequency resolution is centered on `__resolve_freq()`, `cpufreq_driver_resolve_freq()`, `__cpufreq_driver_target()`, and `__target_index()`, which bridge policy limits to table-backed or driver-native transitions.
- QoS and policy constraints are tracked via `policy->constraints` plus `min_freq_req`, `max_freq_req`, and `boost_freq_req`.

## Control Flow
- Boot-time setup starts in `cpufreq_core_init()`, which creates the global `cpufreq` kobject and chooses the default governor name.
- Driver registration enters through `cpufreq_register_driver()`: validate callback combinations, publish `cpufreq_driver`, optionally create the global boost sysfs file, register the CPU subsystem interface, then install hotplug callbacks.
- CPU/policy bring-up flows through `cpufreq_add_dev()` -> `cpufreq_online()` -> `cpufreq_policy_alloc()`/`cpufreq_policy_online()`. The core calls the driver's `->init()`, validates/sorts frequency tables, installs QoS requests, creates sysfs files and stats, registers energy-model/cooling hooks, and finally initializes the governor or setpolicy path.
- Policy changes funnel through `cpufreq_set_policy()`: read aggregated QoS limits, call the driver's `->verify()`, resolve min/max against available frequencies, update scheduler pressure, then either invoke `->setpolicy()` or re-run governor limits/switch governors.
- Slow transitions run through `__cpufreq_driver_target()`, which resolves the requested frequency and dispatches either to `->target()` or `->target_index()`. `__target_index()` emits PRE/POST notifications, supports optional intermediate frequencies, and restores bookkeeping on failure.
- Fast-switch paths use `cpufreq_driver_fast_switch()` and skip notifier chains, updating `policy->cur`, scheduler frequency scale, tracepoints, and cpufreq stats directly.
- CPU teardown follows `cpufreq_offline()`/`cpufreq_remove_dev()`, stopping governors, invoking driver `->offline()`/`->exit()`, removing symlinks and cooling devices, and freeing policy objects after kobject release completion.
- System suspend/resume uses `cpufreq_suspend()` and `cpufreq_resume()` to stop governors around driver `->suspend()`/`->resume()` callbacks and set the `cpufreq_suspended` gate.

## Dependencies
- Relies on the public CPUFreq API from `<linux/cpufreq.h>` and the CPU subsystem from `<linux/cpu.h>`.
- Integrates with PM QoS (`<linux/pm_qos.h>`), kernel object/sysfs infrastructure, workqueues, notifier chains, and hotplug state management.
- Uses tracepoints from `<trace/events/power.h>`, thermal cooling support via `<linux/cpu_cooling.h>`, idle accounting through `get_cpu_idle_time_*()`, and scheduler helpers such as `arch_set_freq_scale()`.
- Depends on freq-table helpers and stats helpers implemented elsewhere in the same directory, especially `cpufreq_table_validate_and_sort()` and `cpufreq_stats_*()`.

## Integration Points
- Platform drivers register one `struct cpufreq_driver` and are called back through `->verify`, `->init`, `->target` or `->target_index`, optional `->fast_switch`, `->setpolicy`, `->online`/`->offline`, `->suspend`/`->resume`, `->set_boost`, and related hooks.
- Governors integrate through `cpufreq_register_governor()` and are bound per policy through `cpufreq_set_policy()`, `cpufreq_init_governor()`, `cpufreq_start_governor()`, and `cpufreq_governor_limits()`.
- Sysfs users interact with `scaling_*`, `cpuinfo_*`, governor, and boost files generated here, while notifier clients subscribe through `cpufreq_register_notifier()`.
- Thermal, scheduler, and energy-model subsystems are coupled via cooling registration, `cpufreq_update_pressure()`, fast-switch accounting, and `cpufreq_ready_for_eas()`.

## Risks
- The file is concurrency-heavy: policy rwsems, `cpufreq_driver_lock`, `cpufreq_governor_mutex`, `cpufreq_fast_switch_lock`, notifier ordering, and hotplug callbacks must remain consistent or policies can race with sysfs, governor work, or CPU online/offline.
- Fast switching and transition notifiers are intentionally mutually exclusive. Regressions here can silently break notifier consumers or create illegal in-IRQ slow paths.
- `__target_index()` has subtle rollback logic for intermediate frequencies and async-notification drivers. Partial changes in that path can leave `policy->cur` and hardware out of sync.
- Boost and QoS updates are spread across global and per-policy state. A failed boost propagation rolls back the global flag, so partial error handling changes could desynchronize userspace-visible state.
- Policy teardown waits on kobject release; leaking references from sysfs or helper APIs can block unload or CPU removal.

## Test/Build Signals
- Build signals come from exported symbol use across cpufreq drivers and governors: a broken signature or callback contract here will cascade widely.
- Successful bring-up requires `cpufreq_register_driver()` to leave at least one initialized policy; otherwise the driver is auto-unregistered with `-ENODEV`.
- Runtime observability exists through policy sysfs nodes, `trace_cpu_frequency`, debug messages around transitions/governor switches, and `cpufreq_stats_record_transition()`.
- Good regression targets include CPU hotplug, governor switching, suspend/resume, boost toggling, fast-switch capable drivers, and drivers using intermediate-frequency callbacks.
