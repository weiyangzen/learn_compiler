# Research: sources/linux/drivers/cpuidle/cpuidle-powernv.c

## Purpose
This PowerNV cpuidle driver exposes platform-supported firmware idle states on bare-metal POWER systems. It builds a cpuidle state table dynamically from OPAL-provided idle capabilities and handles CPU hotplug enable/disable transitions.

## Important APIs/Data Structures
- `powernv_idle_driver` is the shared `cpuidle_driver`.
- `powernv_states[]` is the local state table template, seeded with the polling `snooze` state.
- `stop_psscr_table[]` caches POWER stop-state register values/masks for stop-based idle states.
- `powernv_add_idle_states()` filters firmware-discovered idle states by support flags, latency threshold, timer-stop behavior, and stop-state validity.
- `snooze_loop()`, `nap_loop()`, `fastsleep_loop()`, and `stop_loop()` are the runtime entry functions for different idle types.

## Control Flow
- `powernv_idle_probe()` validates that cpuidle is not overridden, checks for OPAL firmware, sets the state-table source, and dynamically appends supported states.
- `powernv_cpuidle_driver_init()` compacts only enabled states into the driver and constrains the driver cpumask to `cpu_present_mask`.
- `powernv_processor_idle_init()` registers the driver and installs CPU hotplug callbacks that enable or disable cpuidle devices on online/dead transitions.
- Runtime state entry varies by state type: polling snooze, NAP, fastsleep, or architecture stop instruction with precomputed PSSCR values.

## Dependencies
- POWER platform firmware support including OPAL.
- Generic cpuidle framework.
- Architecture-specific idle helpers such as `power7_idle_type()` and `arch300_idle_type()`.

## Integration Points
- Enabled by `CONFIG_POWERNV_CPUIDLE`.
- Consumes platform idle-state data populated elsewhere in the PowerNV firmware/arch code (`pnv_idle_states`, `nr_pnv_idle_states`).
- Integrates with CPU hotplug to disable cpuidle on dead CPUs and re-enable it when CPUs come online.

## Risks
- Runtime-exposed states depend on firmware content and a latency threshold, so the available state set can vary across systems and firmware revisions.
- The driver mixes several low-level power-state mechanisms; mistakes in firmware-provided metadata or stop-state encoding would affect deep-idle entry directly.
- Because it defaults to being present on PowerNV builds, regressions are high impact.

## Test/Build Signals
- Entered by `device_initcall(powernv_processor_idle_init)`.
- Positive signals are successful firmware probing, a state table larger than just snooze on capable systems, and correct hotplug behavior.
- Validation should cover state filtering, timer-stop states under `CONFIG_TICK_ONESHOT`, and wakeup latency expectations.
