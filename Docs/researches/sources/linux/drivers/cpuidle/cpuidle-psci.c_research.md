# Research: sources/linux/drivers/cpuidle/cpuidle-psci.c

## Purpose
This is the main PSCI firmware-based cpuidle driver. It builds per-CPU cpuidle drivers from DT idle-state nodes, stores PSCI suspend parameters, optionally attaches CPUs to hierarchical PM domains, and integrates with syscore and CPU hotplug for domain state management.

## Important APIs/Data Structures
- `struct psci_cpuidle_data` stores per-CPU PSCI state arrays and the optional attached PM-domain device.
- `struct psci_cpuidle_domain_state` stores the current domain-selected PSCI state on each CPU.
- `psci_dt_parse_state_node()` validates and extracts `arm,psci-suspend-param`.
- `psci_dt_cpu_init_idle()` allocates the per-CPU PSCI state array and populates it from DT.
- `psci_dt_cpu_init_topology()` attaches a CPU to DT/genpd topology and rewires the deepest state’s `.enter` / `.enter_s2idle` methods for domain-aware idle.
- `psci_idle_init_cpuhp()` and `psci_idle_init_syscore()` install lifecycle hooks for domain devices.

## Control Flow
- `psci_idle_init()` first checks whether the first CPU has a matching DT idle-state node; if so it creates a faux device that triggers probe.
- Probe iterates over present CPUs, verifies `enable-method = "psci"`, allocates a per-CPU driver with WFI at state 0, parses DT idle states, initializes PSCI idle metadata, registers cpuidle for each CPU, then installs syscore and CPU hotplug hooks.
- Runtime idle entry either calls `psci_cpu_suspend_enter()` directly or routes through domain-aware wrappers that suspend/resume the attached PM domain around the PSCI call.

## Dependencies
- PSCI firmware runtime support.
- DT idle-state parsing and optional DT/genpd topology attachment.
- Generic cpuidle framework, cooling registration, syscore ops, and CPU hotplug APIs.

## Integration Points
- Enabled by `CONFIG_ARM_PSCI_CPUIDLE`.
- Works with `cpuidle-psci-domain.c` when hierarchical PM domains are present.
- Uses a faux device to avoid a normal platform-device dependency and still get a probe-style lifecycle.

## Risks
- The driver’s behavior changes significantly with topology/OSI support and with PREEMPT_RT, so testing must cover both hierarchical and non-hierarchical DT layouts.
- It allocates and registers a separate cpuidle driver per CPU; rollback paths must keep per-CPU state and PM-domain attachments consistent.
- Bad DT `arm,psci-suspend-param` values are rejected explicitly, which is correct but can leave systems with only plain WFI.

## Test/Build Signals
- Entered by `device_initcall(psci_idle_init)`.
- Positive signals are successful DT state parsing, per-CPU registration, optional syscore registration, and CPU hotplug setup.
- Runtime validation should cover normal idle, s2idle entry, PM-domain attachment, and CPU online/offline transitions.
