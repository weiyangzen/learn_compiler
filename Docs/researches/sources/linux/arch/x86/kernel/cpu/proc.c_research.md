# Research: sources/linux/arch/x86/kernel/cpu/proc.c

## Purpose
This file implements x86-specific `/proc/cpuinfo` and, when enabled, per-thread x86 feature reporting. It converts `cpuinfo_x86` state into the familiar userspace text interface.

## Important APIs/data structures
- `show_cpuinfo()`: main formatter for one CPU entry.
- `show_cpuinfo_core()` and `show_cpuinfo_misc()`: SMP- and arch-specific subsections.
- `cpuinfo_op`: `seq_operations` used by procfs iteration.
- `arch_proc_pid_thread_features()`: optional per-task feature dump for shadow stack state.

## Control flow
`c_start()` iterates online CPUs via `cpumask_next()`, `c_next()` advances, and `show_cpuinfo()` prints fields from `struct cpuinfo_x86`. It emits vendor/model identifiers, microcode, frequency, cache geometry, core topology, CPU flags, VMX flags, bug flags, bogomips, address sizes, and power-management flags. Optional thread-feature output reads `task->thread.features` and `features_locked`.

## Dependencies
- Procfs and seq_file infrastructure.
- x86 CPU feature string tables such as `x86_cap_flags`, `x86_bug_flags`, and `x86_power_flags`.
- Topology helpers like `topology_core_cpumask()` and `arch_freq_get_on_cpu()`.

## Integration points
- Serves the public `/proc/cpuinfo` ABI.
- Reflects state populated by CPU detection, topology parsing, microcode loading, and cpufreq reporting.

## Risks
- `/proc/cpuinfo` is ABI-like in practice; formatting changes can break parsers.
- Printed data is aggregated from many subsystems, so stale or partially initialized fields can surface here.
- Large feature loops assume flag tables stay synchronized with bit definitions.

## Test/build signals
- Build-time coverage comes from procfs/seq_file/x86 config combinations.
- Runtime validation is manual or integration-based: inspect `/proc/cpuinfo` and, when enabled, task thread-feature proc output.
