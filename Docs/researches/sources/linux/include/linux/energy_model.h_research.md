# Research: sources/linux/include/linux/energy_model.h

## Purpose
Defines the Energy Model framework API used to describe performance domains and estimate CPU/device energy consumption for scheduler and power-management decisions.

## Important APIs/Data Structures
`struct em_perf_state` stores performance, frequency, power, cost, and inefficiency flags. `struct em_perf_table` is RCU/kref protected. `struct em_perf_domain` tracks the active table, CPU span, state limits, flags, and state count. `struct em_data_callback` lets drivers provide active power and optional cost. APIs register, update, allocate, free, and query performance domains. Inline helpers include `em_pd_get_efficient_state()`, `em_cpu_energy()`, `em_pd_nr_perf_states()`, and `em_perf_state_from_pd()`.

## Control Flow
Drivers register a domain with callbacks. The framework builds an ascending performance-state table, computes costs, and exposes it through RCU. Scheduler code reads the current table under RCU, maps utilization to the lowest sufficient efficient state, and estimates energy as `cost * sum_util`.

## Dependencies
Includes cpumask, device, jump labels, kobject/kref, RCU, cpufreq scheduler, topology, and types. Most APIs compile to stubs when `CONFIG_ENERGY_MODEL` is disabled.

## Integration Points
Integrated with Energy Aware Scheduling, CPUFreq policy domains, thermal capacity limits, device power models, and sched-domain rebuilds.

## Risks
Energy math assumes homogeneous CPUs within a performance domain and valid cost values. RCU locking is required for table reads. 32-bit overflow limits constrain max power and CPU count.

## Test/Build Signals
Signals include `CONFIG_ENERGY_MODEL` and stub builds, scheduler energy selection tests, domain registration failure paths, RCU updates, thermal limit handling, and validation of inefficient state skipping.
