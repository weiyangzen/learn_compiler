# Research: sources/linux/include/linux/cpufreq.h

## Purpose
This header defines the CPU frequency scaling core ABI for policies, drivers, governors, notifiers, frequency tables, boost, fast switching, and OPP/energy-model integration.

## Important APIs/data structures
Important structures include `struct cpufreq_policy`, `struct cpufreq_policy_data`, `struct cpufreq_freqs`, `struct cpufreq_driver`, `struct cpufreq_governor`, `struct gov_attr_set`, `struct governor_attr`, and `struct cpufreq_frequency_table`. Public APIs cover policy lookup, frequency queries, driver/governor registration, transition notifications, table verification and target selection, boost control, fast switching, and generic driver helpers.

## Control flow
Drivers register `struct cpufreq_driver`, initialize policies, verify policy limits, expose frequency tables, and receive target or target-index requests from governors. Governors register callbacks, start on policies, pick frequencies, and invoke driver target helpers. Frequency transitions bracket hardware changes with begin/end notifications unless a driver uses asynchronous notification. Frequency-table helpers resolve relation modes for low, high, closest, and efficient target selection.

## Dependencies
It depends on CPU devices, cpumasks, clocks, completions, kobjects, notifiers, OF, OPP, PM QoS, spinlocks, sysfs, and min/max helpers.

## Integration points
The header connects scheduler frequency invariance, thermal cooling, device-tree performance domains, OPP energy model registration, sysfs policy attributes, PM suspend/resume, and CPU hotplug policy lifetime.

## Risks
Policy locking rules are strict: readers and writers must use the policy rwsem. Frequency units are kHz, while latency fields mix ns and us in named fields. Fast-switch callbacks run from hot paths and must respect driver guarantees. Table sorting flags must match the actual table or target selection can choose wrong frequencies.

## Test/build signals
Builds should cover `CONFIG_CPU_FREQ`, stats, schedutil, OPP/OF, and disabled stubs. Runtime signals include sysfs policy creation, governor transitions, notifier ordering, suspend/resume frequency restore, boost toggling, and table validation failures.
