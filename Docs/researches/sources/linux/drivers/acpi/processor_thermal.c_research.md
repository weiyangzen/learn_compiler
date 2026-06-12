# Research: sources/linux/drivers/acpi/processor_thermal.c

## Purpose
This file implements the passive-cooling side of the ACPI processor driver. It exposes each processor as a thermal cooling device and combines cpufreq reduction with ACPI throttling states to realize cooling levels.

## Important APIs/Data Structures
- Per-package reduction state is tracked through `cpufreq_thermal_reduction_step`.
- `cpufreq_get_max_state()`, `cpufreq_get_cur_state()`, and `cpufreq_set_cur_state()` model cpufreq-driven cooling levels.
- `cpufreq_update_thermal_limit()` updates the thermal `freq_qos` request for a CPU.
- `processor_cooling_ops` implements thermal callbacks.
- `acpi_processor_thermal_init()` and `acpi_processor_thermal_exit()` register/unregister the cooling device and sysfs links.

## Control Flow
- When cpufreq policy appears, `acpi_thermal_cpufreq_init()` adds a max-frequency QoS request for each related CPU and refreshes the thermal cooling device.
- `processor_get_max_state()` reports cpufreq steps plus additional ACPI throttling states if throttling exists.
- `processor_set_cur_state()` uses cpufreq reduction first; if the requested state exceeds cpufreq capacity it saturates cpufreq and uses ACPI throttling for the remainder.
- Init registers a cooling device named `Processor` and creates bi-directional sysfs links between the ACPI device and thermal device.

## Dependencies
- Depends on cpufreq, freq QoS, the thermal framework, topology helpers, and the throttling submodule.
- Uses `per_cpu(processors, cpu)` state created by the main processor driver.

## Integration Points
- The file is the glue between generic thermal governors and CPU performance controls.
- It shares the same `struct acpi_processor` with perflib and throttling, so cooling decisions can span both cpufreq and ACPI T-states.

## Risks
- Package-level reduction state is emulated from online CPUs; hot-unplug can temporarily lose the remembered reduction step.
- Cooling correctness depends on cpufreq policy availability. Without cpufreq support, only ACPI throttling contributes.
- Mixed cpufreq/throttling accounting must stay in sync with `acpi_processor_max_state()` or governors may request invalid states.

## Test/Build Signals
- The cpufreq path is compiled only under `CONFIG_CPU_FREQ`; otherwise stub helpers reduce the module to throttling-only exposure.
- Runtime verification should cover policy create/remove notifiers, thermal sysfs link creation, and combined cpufreq-plus-throttling state transitions.
