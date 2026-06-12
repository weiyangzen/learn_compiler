# Research: sources/linux/drivers/cpuidle/cpuidle-psci-domain.c

## Purpose
This file builds generic PM domains for CPU idle topology on PSCI systems. It translates DT hierarchical idle-state descriptions into genpd providers and optionally wires them for OS-initiated suspend (OSI) operation.

## Important APIs/Data Structures
- `struct psci_pd_provider` tracks each created provider node in a linked list for teardown.
- `psci_pd_init()` allocates a genpd from DT idle-state data, configures its flags, initializes it, and registers it as an OF provider.
- `psci_pd_power_off()` is the OSI-mode power-off hook that forwards the chosen domain state to `psci_set_domain_state()`.
- `psci_pd_remove()` tears down all registered providers and their domains.

## Control Flow
- `psci_idle_init_domains()` registers a platform driver matched on `arm,psci-1.0`.
- Probe scans the PSCI node’s children for `#power-domain-cells`, initializes a genpd per matching child, links the resulting domains into a CPU-topology hierarchy with `dt_idle_pd_init_topology()`, and then tries to switch PSCI into OSI or PC mode.
- If any step fails, it removes the topology and all registered providers.

## Dependencies
- Generic PM domains and DT idle genpd helpers.
- PSCI runtime support, especially OSI capability detection and mode switching.
- Shared helper declarations from `cpuidle-psci.h`.

## Integration Points
- Complements `cpuidle-psci.c` by creating the PM-domain topology that the runtime PSCI cpuidle driver attaches CPUs to.
- Consumes hierarchical idle-state DT data below the PSCI firmware node.
- Uses `core_initcall()` so PM domains are ready early.

## Risks
- Hierarchical topology support is sensitive to DT correctness; malformed domain nodes block setup.
- PREEMPT_RT changes behavior by forcing domains to remain runtime-PM active outside system suspend.
- PSCI mode switching failures leave the whole domain model unusable.

## Test/Build Signals
- Built when `CONFIG_ARM_PSCI_CPUIDLE_DOMAIN` is enabled.
- Positive signals are successful genpd provider registration, topology linking, and the informational log about OSI or PC mode.
- Validation should include teardown on partial failure and correct domain-state propagation during idle.
