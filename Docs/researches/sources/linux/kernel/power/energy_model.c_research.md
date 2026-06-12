# Research: sources/linux/kernel/power/energy_model.c

## Purpose
`energy_model.c` implements the kernel Energy Model framework for devices with DVFS. It registers performance domains, computes performance/cost tables, supports runtime table updates, exposes debugfs data, notifies netlink listeners, and integrates CPU energy data with CPUFreq and scheduler topology.

## Important APIs/Data Structures
- `em_pd_mutex` serializes registration, update, and unregister paths; `em_pd_list_mutex`, `em_pd_list`, and `em_pd_ida` track domains by ID.
- `struct em_perf_domain`, `struct em_perf_table`, and `struct em_perf_state` hold domain metadata and RCU-protected performance states.
- Table APIs: `em_table_alloc()`, `em_table_free()`, `em_dev_compute_costs()`, and `em_dev_update_perf_domain()`.
- Registration APIs: `em_dev_register_perf_domain()`, `em_dev_register_pd_no_update()`, and `em_dev_unregister_perf_domain()`.
- Lookup/update APIs: `em_pd_get()`, `em_cpu_get()`, `em_adjust_cpu_capacity()`, `em_dev_update_chip_binning()`, `em_update_performance_limits()`, and `em_rebuild_sched_domains()`.
- Netlink support functions under `CONFIG_NET`: `for_each_em_perf_domain()` and `em_perf_domain_get_by_id()`.

## Control Flow
Registration validates input, serializes with `em_pd_mutex`, rejects duplicate domains, validates CPU masks and equal capacities for CPU domains, determines flags for microwatts or artificial costs, allocates a domain and ID, builds an EM table via driver callbacks, computes linear CPU performance and costs, installs the table under RCU, links CPU devices to the domain, updates CPUFreq inefficiency markers, creates debugfs files, adds the domain to the global list, and sends a create notification. Runtime updates take a new table, swap it into the domain with RCU assignment, update CPUFreq efficiencies, free the old table by kref/RCU, and notify userspace. Capacity and chip-binning updates duplicate the table, recalculate performance/power/costs, and reuse the runtime update path. Unregister removes non-CPU domains from the global list, notifies deletion, removes debugfs, frees the table, ID, and domain.

## Dependencies
- CPU, CPUFreq, cpumask, scheduler topology, OPP power calculation, debugfs, RCU, kref, IDA, mutex, and slab infrastructure.
- `linux/energy_model.h` defines public EM structures, flags, and helpers.
- `em_netlink.h` supplies lifecycle notification hooks and netlink iterator declarations/stubs.
- Scheduler energy-aware scheduling consumes computed CPU performance/cost data.

## Integration Points
- CPUFreq/devfreq or platform drivers register performance domains with active-power callbacks.
- CPUFreq tables are annotated with inefficient frequencies when EM detects non-improving cost.
- Scheduler domains can be rebuilt asynchronously after EM changes.
- Debugfs exposes `/sys/kernel/debug/energy_model/...` domain, CPU, flag, ID, and performance-state files.
- Generic netlink exposes domain/table queries and lifecycle events when networking is enabled.

## Risks
- Driver callbacks must return strictly increasing frequencies and valid nonzero power/cost values.
- CPU performance domains require all CPUs in the span to have the same capacity; heterogeneous masks are rejected.
- Lock ordering is important: code documents that `em_pd_list_mutex` holders must not take `em_pd_mutex`.
- RCU table swapping requires readers to use `em_perf_state_from_pd()` under RCU and writers to manage krefs correctly.
- This source contains duplicated comments and a duplicated `pr_debug()` argument line in the shown subset; build and formatting review should catch whether those are transcription artifacts or real issues.

## Test/Build Signals
- Build should cover `CONFIG_ENERGY_MODEL`, `CONFIG_DEBUG_FS`, `CONFIG_NET`, CPUFreq, and devfreq-related configurations.
- Registration tests should cover invalid inputs, duplicate domains, non-increasing frequencies, invalid power/cost, heterogeneous CPU capacity masks, artificial EM, and microwatt enforcement.
- Runtime tests should verify debugfs output, netlink create/update/delete notifications, RCU-safe table updates, chip-binning updates, performance-limit updates, CPU capacity adjustment retry work, and scheduler-domain rebuild scheduling.
