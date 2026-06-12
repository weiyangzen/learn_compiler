# Research: sources/linux/drivers/cpuidle/cpuidle-riscv-sbi.c

## Purpose
Implements the RISC-V SBI cpuidle backend. It builds per-CPU cpuidle drivers from DT idle-state nodes, optionally models CPU power-domain topology through generic PM domains, and enters firmware suspend states via `riscv_sbi_hart_suspend()`.

## Important APIs/Data Structures
- `struct sbi_cpuidle_data`: per-CPU state table pointer plus optional attached PM-domain device.
- `struct sbi_domain_state`: per-CPU scratch state used when a genpd governor chooses a shared/domain idle state.
- `sbi_cpuidle_enter_state()`, `__sbi_enter_domain_idle_state()`: direct CPU-state entry and domain-aware entry paths.
- `sbi_dt_parse_state_node()`, `sbi_cpuidle_dt_init_states()`: parse `riscv,sbi-suspend-param` from DT idle states.
- `sbi_pd_init()`, `sbi_genpd_probe()`: create DT-driven CPU PM domains when `CONFIG_DT_IDLE_GENPD` is enabled.

## Control Flow
`sbi_cpuidle_init()` registers a synthetic platform device/driver pair only when SBI HSM support exists. Probe detects whether OSI-style hierarchical idle is usable, optionally creates `/cpus/power-domains` genpds, then initializes each present CPU by creating a one-CPU `cpuidle_driver`, parsing DT states through `dt_init_idle_driver()`, attaching runtime PM devices if topology is present, and registering the driver with the cpuidle core. Idle entry either uses the raw per-CPU SBI state table or, for domain entry, suspends the PM domain/runtime PM device, enters context-tracking idle, invokes `riscv_sbi_hart_suspend()`, then resumes PM state and clears cached domain state.

## Dependencies
Depends on the cpuidle core, RISC-V SBI/HSM suspend support, DT CPU idle-state bindings, CPU PM/context tracking, and optionally `dt_idle_genpd` helpers plus runtime PM/genpd infrastructure. CPU hotplug callbacks are used when topology-aware idle is active.

## Integration Points
Integrates with `dt_idle_states.c` for generic state parsing, `dt_idle_genpd.c` for hierarchical CPU domains, the cpuidle core for registration, and CPU cooling via `cpuidle_cooling_register()`. The deepest DT state can be rewritten to use domain-aware entry callbacks when OSI topology is available.

## Risks
Failure modes are mostly firmware and DT driven: missing `riscv,sbi-suspend-param`, inconsistent CPU idle-state descriptions, or incomplete `power-domains` properties disable deeper idle. The failure unwind loops over prior CPUs and assumes the probed CPU numbering matches successful earlier registrations. Domain-state handoff is per-CPU scratch state, so incorrect PM-domain sequencing would mis-program shared idle depth.

## Test/Build Signals
Built as an `arch_initcall()`-registered driver, not a loadable module in this file. Success is signaled by probe logs such as idle driver registration for all CPUs; `cpuidle_disabled()` short-circuits registration. Build-time behavior changes under `CONFIG_DT_IDLE_GENPD`, and runtime behavior changes depending on SBI HSM/OSI support and DT topology presence.
