# Research: sources/linux/arch/x86/kernel/itmt.c

## Purpose
This file wires Intel Turbo Boost Max Technology 3.0 support into x86 scheduler topology handling. It tracks whether the platform is ITMT-capable, stores per-CPU asymmetric scheduling priorities, exposes debugfs controls, and triggers scheduler-domain rebuilds when ITMT support is enabled or disabled.

## Important APIs/data structures
- `DEFINE_PER_CPU_READ_MOSTLY(int, sched_core_priority)`: per-CPU priority used by `arch_asym_cpu_priority()`.
- `sched_set_itmt_support()`: creates debugfs knobs, marks the system ITMT-capable, enables scheduling preference, and rebuilds scheduler domains.
- `sched_clear_itmt_support()`: removes debugfs knobs, clears capability state, and disables asymmetric scheduling if it had been active.
- `sched_set_itmt_core_prio(int prio, int cpu)`: updates per-CPU priority values, typically from the pstate driver.
- `sched_itmt_enabled_write()`: debugfs write handler that toggles runtime enablement and forces topology rebuild.
- `sched_core_priority_show()`: seqfile callback that dumps current per-CPU priorities.
- `itmt_update_mutex`: serializes capability toggles and debugfs-driven state changes.

## Control flow
Platform code or a pstate driver first populates per-CPU priorities through `sched_set_itmt_core_prio()`. After priorities exist, `sched_set_itmt_support()` marks the system as capable, creates `sched_itmt_enabled` and `sched_core_priority` under `arch_debugfs_dir`, defaults runtime enablement to on, and sets `x86_topology_update` before calling `rebuild_sched_domains()`. Runtime toggling happens through `sched_itmt_enabled_write()`, which compares the old and new boolean values and rebuilds domains only on state transitions. `sched_clear_itmt_support()` removes the exported files and disables asymmetric scheduling if the platform revokes support.

## Dependencies
- Scheduler interfaces: `rebuild_sched_domains()`, `arch_asym_cpu_priority()`.
- x86 topology state via `x86_topology_update`.
- debugfs helpers: `debugfs_create_file_unsafe()`, `debugfs_create_file()`, bool file helpers, seqfile show helpers.
- CPU iteration macros such as `for_each_possible_cpu`.

## Integration points
- Consumed by x86 frequency/pstate logic that detects ITMT capability and computes boost-based priority ordering.
- Feeds scheduler asymmetric CPU selection through `arch_asym_cpu_priority()`.
- Publishes status under `/sys/kernel/debug/x86/` via the global `arch_debugfs_dir` exported elsewhere.

## Risks
- Calling `sched_set_itmt_support()` before priorities are initialized would produce enabled-but-meaningless asymmetric scheduling.
- Debugfs creation failure returns `-ENOMEM` after partially creating state; callers need to tolerate no ITMT exposure.
- Rebuilding scheduler domains is global and relatively invasive, so unnecessary toggles should be avoided.
- The code assumes consumers will not call the support toggles while holding hotplug locks, matching the function comments.

## Test/build signals
- Build coverage depends on x86 kernel builds with debugfs and scheduler asymmetry support.
- Runtime signals include presence of `x86/sched_itmt_enabled` and `x86/sched_core_priority` in debugfs and observable scheduler-domain rebuilds on toggles.
- Per-CPU priorities can be sanity-checked through the seqfile dump output.
