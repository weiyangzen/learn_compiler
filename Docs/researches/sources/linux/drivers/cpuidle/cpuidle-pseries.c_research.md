# Research: sources/linux/drivers/cpuidle/cpuidle-pseries.c

## Purpose
This driver implements cpuidle for IBM pSeries guests. It supports polling snooze plus CEDE-based idle states, differentiates shared versus dedicated partition behavior, and can adjust CEDE latency assumptions using firmware-provided XCEDE metadata.

## Important APIs/Data Structures
- `pseries_idle_driver` is the shared driver object.
- `shared_states[]` and `dedicated_states[]` hold the possible idle-state tables.
- `snooze_loop()`, `shared_cede_loop()`, and `dedicated_cede_loop()` are the runtime state-entry functions.
- XCEDE parsing structures (`xcede_latency_record`, `xcede_latency_payload`, `xcede_latency_parameter`) model the RTAS `ibm,get-system-parameter` response for CEDE latency settings.
- `fixup_cede0_latency()` adjusts default CEDE latency from firmware-advertised extended CEDE records when available.

## Control Flow
- `pseries_idle_probe()` rejects explicit idle overrides, checks for SPLPAR firmware support, chooses shared or dedicated state tables based on partition mode, optionally fixes up CEDE latency on POWER10-capable systems, and enables snooze timeout handling when a deeper state exists.
- `pseries_cpuidle_driver_init()` compacts the chosen state table into the driver.
- `pseries_processor_idle_init()` registers the driver and installs CPU hotplug callbacks for online/dead transitions.
- Runtime idle entry either spins in snooze or yields to the hypervisor through CEDE.

## Dependencies
- PowerPC pSeries firmware and hypervisor interfaces, including RTAS and PLPAR wrappers.
- Generic cpuidle framework.
- CPU hotplug and runlatch helpers.

## Integration Points
- Enabled by `CONFIG_PSERIES_CPUIDLE`.
- Uses firmware feature detection and partition mode to choose runtime behavior rather than exposing multiple build-time drivers.
- Integrates with CPU hotplug to pause/resume cpuidle devices as virtual CPUs change state.

## Risks
- CEDE latency on older systems is estimated conservatively unless firmware provides better data, so governor decisions may be imperfect.
- Partition mode and firmware feature detection directly change the exposed idle-state table.
- Like the PowerNV path, this defaults to being available on supported builds, so regressions have wide reach.

## Test/Build Signals
- Entered by `device_initcall(pseries_processor_idle_init)`.
- Positive signals are correct shared-versus-dedicated table selection, successful driver registration, and sane snooze timeout behavior.
- Validation should include RTAS XCEDE parsing on firmware that supports it and correct idle behavior across CPU hotplug events.
