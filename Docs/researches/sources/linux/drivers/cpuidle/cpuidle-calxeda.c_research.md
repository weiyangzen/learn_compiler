# Research: sources/linux/drivers/cpuidle/cpuidle-calxeda.c

## Purpose
This file implements a simple two-state cpuidle driver for Calxeda/Highbank systems, using PSCI CPU suspend to enter a deeper power-gated state.

## Important APIs/Data Structures
- `CALXEDA_IDLE_PARAM` encodes the PSCI power-state parameter used for the power-gated state.
- `calxeda_idle_finish()` performs the actual `psci_ops.cpu_suspend()` call.
- `calxeda_pwrdown_idle()` wraps the suspend path with `cpu_pm_enter()` / `cpu_pm_exit()`.
- `calxeda_idle_driver` defines WFI plus a `PG` state.

## Control Flow
- Probe simply registers the static cpuidle driver.
- Deep idle entry calls `cpu_suspend()` with `calxeda_idle_finish()` as the finisher and returns the state index on success.

## Dependencies
- PSCI runtime support and ARM CPU suspend backend.
- Generic cpuidle framework.

## Integration Points
- Built when `CONFIG_ARM_HIGHBANK_CPUIDLE` is enabled.
- Uses a builtin platform driver and expects platform instantiation elsewhere in the ARM Highbank stack.

## Risks
- The PSCI parameter is hard-coded and assumes the firmware contract remains stable for the targeted hardware.
- There is no dynamic DT or firmware-driven state discovery.

## Test/Build Signals
- Build signal is inclusion of `cpuidle-calxeda.o`.
- Runtime validation should show registration of two states and successful entry into the deeper power-gated state without resume failures.
