# Research: sources/linux/include/linux/arch_topology.h

## Purpose
This header defines architecture topology interfaces for CPU capacity, frequency invariance, hardware pressure, and generic CPU sibling topology.

## Important APIs and Data Structures
It declares topology normalization/update helpers, device-tree CPU capacity parsing, per-CPU `capacity_freq_ref`, per-CPU `arch_freq_scale`, and per-CPU `hw_pressure`. Inline getters return these per-CPU values. `enum scale_freq_source` names cpufreq, architecture, CPPC, and virtual frequency-scale sources. `struct scale_freq_data` pairs a source with a setter callback. `struct cpu_topology` stores thread, core, cluster, package IDs and sibling masks. Under `CONFIG_GENERIC_ARCH_TOPOLOGY`, the `cpu_topology` array and topology accessor macros are exported along with initialization, storage, mask-update, removal, reset, ACPI parsing, and max-ratio helpers.

## Control Flow
Frequency and pressure data are updated by architecture or cpufreq code, then read by scheduling and topology consumers through inline getters. With generic topology enabled, architecture code stores CPU topology, updates sibling masks, and exposes masks through macros. Without it, `topology_core_has_smt()` simply returns false.

## Dependencies
It includes `linux/types.h` and `linux/percpu.h`, uses `cpumask_t`, `NR_CPUS`, and forward-declares `struct device_node`. Generic topology support depends on architecture code and firmware descriptions from ACPI or device tree.

## Integration Points
Schedulers, energy-aware placement, cpufreq, ACPI/OF CPU parsing, and rescale logic integrate through this header. The per-CPU frequency and pressure values feed capacity-aware scheduling decisions.

## Risks
Topology data can be firmware-derived and may be incomplete or wrong, especially SMT detection on architectures without architectural SMT reporting. Per-CPU scale values must be updated consistently across all CPUs in a mask. Incorrect sibling masks can mislead load balancing, cache sharing, and capacity calculations.

## Test and Build Signals
Build signals include `CONFIG_GENERIC_ARCH_TOPOLOGY` and architecture-specific topology providers. Runtime signals include correct `/sys/devices/system/cpu` topology, stable scheduler capacity values, accurate frequency invariance under cpufreq changes, and sane behavior during CPU hotplug.
