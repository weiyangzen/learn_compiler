# Research: sources/linux/drivers/base/arch_topology.c

## Purpose
Implements generic architecture CPU-topology handling: frequency invariance sources, hardware pressure updates, CPU capacity parsing/normalization, and CPU-package/core/thread/cluster topology discovery from DT or ACPI.

## Important APIs/data structures
- Per-CPU state: `sft_data`, `arch_freq_scale`, `hw_pressure`, `capacity_freq_ref`.
- Global topology structures: `cpu_topology[NR_CPUS]`, `raw_capacity`, `scale_freq_counters_mask`, `scale_freq_invariant`.
- Exported APIs: `topology_set_scale_freq_source()`, `topology_clear_scale_freq_source()`, `topology_update_hw_pressure()`, `cpu_topology`, and multiple sibling-mask helpers via other headers.
- Initialization/parsing helpers: `topology_parse_cpu_capacity()`, `parse_dt_topology()`, `parse_acpi_topology()`, `init_cpu_topology()`, `store_cpu_topology()`, and `update_siblings_masks()`.

## Control flow
- Frequency invariance support is maintained by registering/clearing per-CPU scale-frequency providers and rebuilding scheduler domains when the invariance status changes.
- CPU capacity can come from DT `capacity-dmips-mhz`, ACPI CPPC highest performance, or later cpufreq-policy notifications; normalization converts raw values into scheduler capacity scale.
- DT topology parsing walks `/cpus/cpu-map` recursively through sockets, clusters, cores, and threads, while ACPI parsing derives similar fields from PPTT helpers.
- `init_cpu_topology()` resets defaults, parses firmware topology, falls back to reset-on-error, then fetches early cache info. `store_cpu_topology()` provides a minimal runtime fallback for CPUs lacking firmware-populated topology.

## Dependencies
- Scheduler topology and capacity infrastructure, cpufreq, cpumasks, cacheinfo, ACPI CPPC/PPTT, device tree parsing, workqueues, and tracing.
- Built only with `CONFIG_GENERIC_ARCH_TOPOLOGY`; large sections are further gated by `CONFIG_CPU_FREQ`, `CONFIG_ACPI_CPPC_LIB`, and architecture symbols.

## Integration points
- Directly feeds scheduler domain construction, energy-aware scheduling, SMT topology reporting, and CPU capacity metrics.
- Uses cpufreq notifier hooks and work items to avoid lock-order issues while updating topology-derived scheduler state.

## Risks
- Partial or inconsistent firmware topology/capacity data forces fallback behavior that can silently reduce scheduler fidelity.
- Several paths intentionally rebuild scheduling domains, which is powerful but costly and sensitive to timing.
- The file mixes boot-time parsing, runtime scaling, and hotplug sibling maintenance, so regressions can surface in very different subsystems.

## Test/build signals
- `core_initcall(register_cpufreq_notifier)` and `core_initcall(free_raw_capacity)` show early integration into boot.
- Debug logging documents capacity parsing and topology rebuild events.
- Successful topology exposure is observable indirectly through scheduler behavior, SMT thread counts, and populated sibling masks.
