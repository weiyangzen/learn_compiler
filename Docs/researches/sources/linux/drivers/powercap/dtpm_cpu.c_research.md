# Research: sources/linux/drivers/powercap/dtpm_cpu.c

## Purpose
This DTPM backend registers CPU performance domains as powercap leaf nodes using the energy model and enforces power limits through cpufreq frequency QoS.

## Important APIs and Data Structures
- `struct dtpm_cpu` wraps a DTPM node, `freq_qos_request`, and representative CPU number.
- Per-CPU `dtpm_per_cpu` maps all CPUs in a cpufreq policy to the shared DTPM CPU node.
- `dtpm_ops` implements set/get/update/release for CPU performance domains.
- CPU hotplug callbacks refresh power numbers when online masks change.

## Control Flow
Subsystem setup maps a DT CPU node to a CPU ID, obtains its cpufreq policy and energy model, allocates a `dtpm_cpu`, initializes and registers it, marks all related CPUs as sharing the node, then adds a max-frequency QoS request. Setting a power limit chooses the highest EM performance state not exceeding the requested power for currently online CPUs, updates QoS, and returns the enforced power. Current power scales the matching EM state by scheduler utilization. Hotplug callbacks call `dtpm_update_power()` at online/offline points chosen for consistent CPU masks. Release removes QoS, clears per-CPU mappings, and frees the node.

## Dependencies
The backend depends on cpufreq, CPU hotplug, energy model, scheduler utilization, OF CPU node mapping, freq QoS, and DTPM core exports.

## Integration Points
`dtpm_cpu_ops` is included by the DTPM subsystem table when `CONFIG_DTPM_CPU` is enabled. It is invoked by `dtpm.c` for DT hierarchy leaves whose node maps to a CPU. Enforced limits appear as cpufreq max constraints.

## Risks
`set_pd_power_limit()` uses `table[i - 1]`, so requests below the minimum EM power rely on higher-level clamping to avoid underflow. Artificial energy models are rejected. Shared policy handling assumes all related CPUs map to the same `dtpm_cpu`. Hotplug correctness depends on callbacks running at stages where `cpu_online_mask` matches the intended calculation.

## Test and Build Signals
Build requires `CONFIG_DTPM_CPU`, `ENERGY_MODEL`, `SMP`, and cpufreq support. Runtime tests should verify registration for CPU DT nodes, rejection without valid EM, power updates on CPU hotplug, QoS limit changes after powercap writes, utilization-scaled power reads, and release cleanup.
