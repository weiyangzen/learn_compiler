# Research: sources/linux/drivers/cpuidle/cpuidle-tegra.c

## Purpose
Provides the Tegra ARM cpuidle driver, exposing Tegra C1, C7, and CC6 style idle states and handling SoC-specific constraints around CPU-core and CPU-cluster power-down.

## Important APIs/Data Structures
- `enum tegra_state`: indexes C1, C7, and CC6.
- `tegra_cpuidle_state_enter()`: shared low-level entry path for powered-down states.
- `tegra_cpuidle_coupled_barrier()`: synchronizes coupled cluster shutdown and aborts on pending SGIs.
- `tegra_cpuidle_adjust_state_index()`: rewrites requested state based on CPU/chip limitations.
- `tegra_idle_driver`: static `cpuidle_driver` with `CPUIDLE_FLAG_TIMER_STOP`, `CPUIDLE_FLAG_RCU_IDLE`, and `CPUIDLE_FLAG_COUPLED` usage.

## Control Flow
Probe checks PMC suspend readiness, disables unsupported states based on PM-sleep support and chip ID, optionally retunes the Tegra114/124 C7 state, then registers the cpuidle driver for `cpu_possible_mask`. Runtime entry goes through `tegra_cpuidle_enter()`, which may downgrade the requested state, uses simple WFI entry for C1, or enters `tegra_cpuidle_state_enter()` for deeper states. CC6 adds a coupled barrier, parks secondaries or powers the cluster off depending on the CPU, and unparks secondaries on return.

## Dependencies
Relies on Tegra SoC PM, PMC, Flow Controller, firmware idle hooks, CPU suspend support, and the cpuidle coupled-state framework. It also depends on ARM cpuidle helpers such as `arm_cpuidle_simple_enter()`.

## Integration Points
Registers with cpuidle core via `cpuidle_register()`. Exposes `tegra_cpuidle_pcie_irqs_in_use()` so PCIe code can disable CC6 on Tegra20. Uses cpuidle core state-disabling support to prune unavailable states at probe time and later at runtime.

## Risks
The code is hardware-workaround heavy: lost SGIs, PCIe IRQ loss on Tegra20, and chip-specific LP2/cluster semantics all affect correctness. Error handling often converts failures to `-1` for cpuidle accounting, so detailed failure provenance can be lost after entry attempts. Cluster-level paths are sensitive to secondary CPU parking timing.

## Test/Build Signals
Built as a builtin platform driver through `builtin_platform_driver()`. Runtime logs include probe deferral, state disable decisions, and one-time state-entry failures. Functional coverage should include Tegra20, Tegra30, and Tegra114/124 differences, plus PM-sleep-disabled kernels.
