# Research: sources/linux/arch/s390/kernel/hiperdispatch.c

## Purpose
Implements the s390 hiperdispatch policy layer that dynamically changes scheduler-visible CPU core capacities based on steal time, topology polarization, and hotplug state.

## Important APIs/Data Structures
- Global policy state: `hd_vl_coremask`, `hd_vmvl_cpumask`, `hd_high_capacity_cores`, `hd_entitled_cores`, `hd_online_cores`, `hd_previous_steal`, and debug counters.
- Topology hooks: `hd_reset_state()`, `hd_add_core()`, `hd_enable_hiperdispatch()`, `hd_disable_hiperdispatch()`.
- Policy engine: `hd_calculate_steal_percentage()`, `hd_steal_avg()`, `hd_update_capacities()`, `hd_capacity_work_fn()`.
- User interfaces: sysctl `s390/hiperdispatch`, sysfs attributes `hd_steal_threshold` and `hd_delay_factor`, and debugfs counters under `arch_debugfs_dir`.
- Tracepoints from `asm/trace/hiperdispatch.h` expose rebuild and work-function decisions.

## Control Flow
- Topology setup code calls `hd_reset_state()` and `hd_add_core()` to rebuild masks and entitlement counts from CPU polarization information.
- Enabling policy checks whether topology support exists and whether there are more online cores than entitled cores; if so it starts delayed work and immediately applies initial capacities.
- The delayed worker locks topology state, computes average steal percentage over medium/low polarized CPUs, decides between greedy mode (all cores high capacity) and conservative mode (only entitled cores high), and schedules a topology rebuild when the target changes.
- `hd_update_times()` accumulates time spent in greedy vs conservative mode for debug accounting.
- Sysctl/sysfs writes update runtime policy knobs and may trigger topology recalculation.

## Dependencies
- Depends on s390 topology and SMP helpers, CPU steal accounting from `kcpustat`, workqueues, sysctl, sysfs, and debugfs.
- Uses `arch_debugfs_dir` from `kdebugfs.c` and scheduler-facing capacity setters such as `smp_set_core_capacity`.

## Integration Points
- The scheduler consumes the capacities that this code writes during topology updates.
- CPU hotplug and topology rebuild paths must call the exposed helper functions in the correct order.
- Debugging and observability come through tracepoints, sysctl, sysfs, and debugfs files.

## Risks
- The code explicitly documents races between topology updates and periodic policy reads; its mutexing reduces but does not eliminate policy churn from stale topology snapshots.
- Wrong polarization accounting can bias scheduler capacity decisions for entire core groups.
- The delayed work path is sensitive to hot-unplug ordering; the file contains special handling for stale counts during CPU removal.
- This is policy, not correctness-critical hardware control, but bad tuning can cause repeated sched-domain rebuilds and measurable performance loss.

## Test/Build Signals
- `late_initcall(hd_init)` registers sysctl, sysfs, and debugfs interfaces, so boot-time initialization is observable.
- Runtime validation comes from toggling `/proc/sys/s390/hiperdispatch`, watching capacity-related tracepoints, and reading the debugfs counters.
- There are no local tests; performance and scheduling behavior are the effective validation surface.
