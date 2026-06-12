# Research: sources/linux/drivers/cpufreq/cppc_cpufreq.c

## Purpose
`cppc_cpufreq.c` is the generic ACPI CPPC cpufreq driver. It uses `_CPC` and `_PSD` data to map policy min/max/desired frequencies onto CPPC performance controls, optionally supports fast switching, and can provide frequency invariance and an energy model on supported systems.

## Important APIs/data structures
- `static struct cpufreq_driver cppc_cpufreq_driver`
- `struct cppc_cpudata`: acquired from CPPC/ACPI helpers and stored in `policy->driver_data`.
- Frequency invariance support:
  - `struct cppc_freq_invariance`
  - `cppc_cpufreq_cpu_fie_init()/exit()`
  - `cppc_scale_freq_tick()` and PCC fallback workqueue path.
- Core policy helpers:
  - `cppc_cpufreq_update_perf_limits()`
  - `cppc_cpufreq_set_target()`
  - `cppc_cpufreq_fast_switch()`
  - `cppc_cpufreq_cpu_init()/exit()`
  - `cppc_cpufreq_get_rate()`
- Sysfs helpers:
  - `auto_select`
  - `auto_act_window`
  - `energy_performance_preference_val`
  - `perf_limited`
  - `freqdomain_cpus`

## Control flow
- `cppc_cpufreq_init()` runs at `late_initcall()` and exits unless ACPI `_CPC` is valid.
- It initializes frequency-invariance support, optionally populates efficiency classes for EM registration, then registers `cppc_cpufreq_driver`.
- `cppc_cpufreq_cpu_init()`:
  - allocates/fills `cppc_cpudata` from `_PSD`, `cppc_get_perf_caps()`, and `cppc_get_perf()`
  - computes min/max policy limits from CPPC perf caps
  - sets shared policy masks according to the CPPC coordination type
  - optionally marks boost support when `highest_perf > nominal_perf`
  - sets an initial desired performance and programs it with `cppc_set_perf()`
  - enables FIE hooks.
- Runtime target changes update `perf_ctrls.desired_perf`, clamp min/max perf limits, and call `cppc_set_perf()`.
- `cppc_cpufreq_get_rate()` samples CPPC feedback counters twice, computes delivered performance, and converts it to kHz; if counters are invalid, it falls back to current desired performance.
- Exit lowers desired performance, removes FIE hooks, and frees `cppc_cpudata`.

## Dependencies
- ACPI CPPC helpers for performance caps, controls, auto-select, EPP, and performance counters.
- cpufreq core, topology frequency-invariance hooks, optional ARM64 energy-model support, workqueues/irq_work for PCC-backed counters.
- Uses ACPI MADT GICC efficiency classes on ARM64 when building an artificial EM.

## Integration points
- Registers a standalone cpufreq driver named `"cppc_cpufreq"`.
- Integrates with scheduler topology by providing `arch_freq_scale` updates.
- Optionally registers an energy model via `register_em` when efficiency classes are meaningful.
- Exposes CPPC control/state through several cpufreq sysfs attributes.

## Risks
- Shared coordination semantics come from firmware; bad `_PSD` data can produce wrong policy sharing.
- Feedback-counter-based rate estimation can fail in low-power states or on PCC-backed systems, requiring fallback paths and asynchronous work.
- The driver is broad and architecture-neutral, so special transition-delay and EM logic for ARM64 adds conditional complexity.

## Test/build signals
- Build/runtime feature gates are explicit:
  - `_CPC` validity
  - optional `CONFIG_ACPI_CPPC_CPUFREQ_FIE`
  - optional ARM64 EM logic.
- `module_param(fie_disabled, int, 0444)` is a runtime control for the FIE path.
- Sysfs attributes offer immediate observability of CPPC state and platform support.
