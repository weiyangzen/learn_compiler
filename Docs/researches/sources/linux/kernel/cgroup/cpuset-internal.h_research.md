# Research: sources/linux/kernel/cgroup/cpuset-internal.h

## Purpose

`cpuset-internal.h` is the shared internal interface for cpuset implementation files. It defines the cpuset state object, legacy and default-hierarchy file identifiers, partition error codes, flag bits, helper accessors, traversal macros, and prototypes used by the common cpuset code and the v1-specific implementation in `cpuset-v1.c`.

## Important APIs and Data Structures

- `struct fmeter` is a small locked frequency meter used by legacy cpuset memory-pressure reporting.
- `enum prs_errcode` records invalid cpuset partition causes such as invalid CPUs, invalid parent, no CPUs, hotplug, housekeeping CPU conflicts, access issues, and remote partition errors.
- `cpuset_flagbits_t` defines bit positions in `struct cpuset::flags`: CPU and memory exclusivity, hardwall memory behavior, memory migration, scheduler load balancing, page spreading, and slab spreading.
- `cpuset_filetype_t` maps cftype private values to cpuset files, covering CPU and memory masks, effective masks, partition files, exclusivity controls, scheduler controls, memory pressure, and spread flags.
- `struct cpuset` embeds `struct cgroup_subsys_state css` and stores configured masks, effective masks, exclusive CPU masks, old memory masks for migration, attach-in-progress state, partition state, deadline bandwidth accounting, a partition notification file, and v1-only memory-pressure/sched-domain fields.
- Inline helpers include `css_cs()`, `task_cs()`, `parent_cs()`, `is_cpuset_online()`, flag tests such as `is_cpu_exclusive()`, `is_sched_load_balance()`, `cpusets_overlap()`, `nr_cpusets()`, and `cpuset_is_populated()`.
- Traversal macros `cpuset_for_each_child` and `cpuset_for_each_descendant_pre` wrap generic css traversal and filter for online cpusets.

## Control Flow

The header does not implement a runtime flow by itself, but it defines the contracts used by cpuset source files. Callers convert from generic cgroup state to cpuset state with `css_cs()` and from tasks to cpusets with `task_cs()`. Parent-child relationships use `parent_cs()` and generic css parent links.

State checks layer cpuset semantics over generic cgroup state. `is_cpuset_online()` requires both css online state and non-dying state. `cpuset_is_populated()` treats cgroups with tasks and cpusets currently in attach processing as populated, which prevents resource masks from being emptied mid-attach.

Tree walkers use generic css iterators but expose cpuset-specific cursors. The macros require RCU read locking and skip offline or dying cpusets. v1 scheduler-domain generation and validation use these walkers to inspect children or descendants while respecting online state.

Conditional declarations split v1 behavior behind `CONFIG_CPUSETS_V1`. When enabled, external functions and `cpuset1_files[]` are declared. When disabled, inline stubs provide no-op behavior or success defaults so common cpuset code can call the same hooks without preprocessor-heavy call sites.

## Dependencies

This header depends on public Linux cgroup, CPU, cpumask, cpuset, spinlock, union-find, and scheduler-isolation headers. It assumes definitions for generic cgroup css traversal, task css lookup, cgroup population checks, static key counts, and lockdep cpuset assertions from surrounding cgroup/cpuset code.

For v1-only fields, it depends on union-find nodes for scheduler-domain grouping and on `struct fmeter` for memory-pressure metrics. For partition state, it depends on `struct cgroup_file` so cpuset partition files can emit notifications.

## Integration Points

- Common cpuset code includes this header to operate on `struct cpuset`, update masks, validate changes, rebuild scheduler domains, and expose common seq-file output.
- `cpuset-v1.c` uses the v1-only fields, file type enum values, traversal macros, and prototypes to implement legacy cgroup files and scheduler-domain generation.
- Generic cgroup code interacts through the embedded `struct cgroup_subsys_state`, cgroup population state, cgroup file notification handle, and task-css lookup.
- Scheduler integration is represented by deadline task counters, load-balance flags, relax-domain level, housekeeping CPU filtering, and `rebuild_sched_domains_locked()`.
- Memory-policy integration is represented by nodemasks, old memory masks, memory migration flags, and page/slab spread flags.

## Risks

- `struct cpuset` is a shared cross-file contract. Reordering, renaming, or changing conditional fields can break common cpuset code, v1 code, scheduler-domain generation, or controller callbacks.
- Configured masks and effective masks have different semantics on default and legacy hierarchies. Code using `cpus_allowed` where `effective_cpus` is required can grant resources outside inherited constraints.
- `cpuset_is_populated()` intentionally treats attach-in-progress as populated. Removing that behavior would reopen races where cpus or mems become empty between attach validation and attach commit.
- Traversal macros require RCU read locking and online-state checks. Using them without the expected locking can race css offlining or release.
- v1 stubs return permissive results when `CONFIG_CPUSETS_V1` is disabled. Callers must not assume v1 validation happened unless that config is enabled.

## Test and Build Signals

- Build both with and without `CONFIG_CPUSETS_V1`; this exercises the real declarations and the inline stub path.
- Build with CPU hotplug, scheduler domains, NUMA, and cpuset support enabled to cover mask fields, nodemasks, deadline counters, and sched-domain prototypes.
- Runtime signals include creating cpusets, moving tasks during mask updates, CPU and memory hotplug, checking effective masks, and reading/writing v1-only files when enabled.
- Lockdep should cover traversal macros and `cpuset_is_populated()` callers because they rely on RCU or cpuset locks.
