# Research: sources/linux/tools/perf/pmu-events/arch/common/common/tool.json

## Purpose
This file defines 14 common perf tool pseudo-event aliases. These values describe measurement metadata or tool-derived quantities such as elapsed/user/system time, PMEM presence, CPU topology counts, slots, SMT state, TSC frequency, core-wide status, and target CPU.

## Important APIs/data structures
Each JSON object uses `EventName`, `ConfigCode`, `BriefDescription`, and `Unit`. The `Unit` is `tool`, distinguishing these pseudo-events from hardware and software kernel perf events. Names include `duration_time`, `user_time`, `system_time`, `has_pmem`, `num_cores`, `num_cpus`, `num_cpus_online`, `num_dies`, `num_packages`, `slots`, `smt_on`, `system_tsc_freq`, `core_wide`, and `target_cpu`.

## Control flow
During generation, perf records these tool-unit aliases in the common event tables. At runtime, the perf tool supplies their values directly or through local system queries, then allows metric expressions to reference them alongside measured counters.

## Dependencies
The file depends on perf's internal `tool` event unit and on code paths that populate pseudo-event values. Some events also depend on host topology discovery, target selection, or platform-specific availability of timing and PMEM information.

## Integration points
Tool events are major integration points for metric formulas because they provide denominators such as elapsed time, topology counts, slots, and system frequency. They integrate with common metrics and CPU-specific metrics that need runtime context in addition to raw PMU counts.

## Risks
Pseudo-events are not directly counted by hardware, so their correctness depends on perf's runtime bookkeeping. Topology-derived values can be wrong in containers, CPU hotplug scenarios, heterogeneous systems, or restricted environments.

## Test/build signals
Signals include generated table compilation and `perf list` visibility under tool events. Runtime checks include metrics that reference `duration_time`, `slots`, or topology pseudo-events and verifying that values are populated for both system-wide and per-process perf stat runs.
