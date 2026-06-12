# Research: sources/linux/drivers/cpuidle/cpuidle-cps.c

## Purpose
This MIPS CPS cpuidle driver exposes progressively deeper coherent wait, non-coherent wait, clock-gated, and power-gated states depending on platform capabilities.

## Important APIs/Data Structures
- `enum cps_idle_state` names the four potential idle states.
- `cps_driver` is the shared `cpuidle_driver`, with deeper states marked `CPUIDLE_FLAG_TIMER_STOP` and optionally `CPUIDLE_FLAG_COUPLED`.
- `cps_nc_enter()` translates a chosen cpuidle index into a `enum cps_pm_state` and enters it with `cps_pm_enter_state()`.
- `cps_cpuidle_unregister()` and `cps_cpuidle_init()` handle registration of the driver and per-CPU `cpuidle_device` structures.

## Control Flow
- `cps_cpuidle_init()` trims the exposed state count based on what `cps_pm_support_state()` reports at runtime.
- If the platform requires coupled coherence, it marks the deeper states with `CPUIDLE_FLAG_COUPLED`.
- It registers the driver, then registers one `cpuidle_device` per possible CPU, copying sibling masks into `coupled_cpus` when coupled idle is enabled.
- `cps_nc_enter()` also clamps overly deep states on siblings of CPU0 so at least one core remains powered.

## Dependencies
- MIPS CPS PM backend from `<asm/pm-cps.h>`.
- Generic cpuidle framework.
- Optional coupled-idle helper infrastructure.

## Integration Points
- Enabled by `CONFIG_MIPS_CPS_CPUIDLE`.
- Uses per-CPU devices with a shared driver, matching the generic cpuidle registration pattern for MIPS.
- Integrates directly with the coupled-idle core through device `coupled_cpus` masks.

## Risks
- Platform capability trimming changes the exposed state set at runtime, so static expectations from Kconfig are insufficient.
- The “CPU0 must remain available” restriction is encoded as a simple sibling check and may not generalize cleanly to other topologies.
- Coupled-idle correctness depends on sibling masks and PM backend behavior lining up.

## Test/Build Signals
- Entered by `device_initcall(cps_cpuidle_init)`.
- Positive signals are successful driver/device registration and sensible state-count reduction logs when some states are unsupported.
- Validation should include coupled-idle behavior on SMP systems and power-gated state entry/exit.
