# Research: sources/linux/drivers/cpufreq/amd_freq_sensitivity.c

## Purpose
`amd_freq_sensitivity.c` is not a cpufreq driver. It is an ondemand-governor extension that uses AMD processor feedback counters to bias frequency selection downward for workloads that are not CPU-bound.

## Important APIs/data structures
- MSR definitions:
  - `MSR_AMD64_FREQ_SENSITIVITY_ACTUAL`
  - `MSR_AMD64_FREQ_SENSITIVITY_REFERENCE`
- Tuning constants:
  - `POWERSAVE_BIAS_MAX`
  - `POWERSAVE_BIAS_DEF`
- `struct cpu_data_t`: per-CPU cached actual/reference counter snapshots and previous chosen frequency.
- `amd_powersave_bias_target()`: main policy hook registered with the ondemand governor.

## Control flow
- `amd_freq_sensitivity_init()` runs at `late_initcall()` time.
- It first checks vendor and platform capability:
  - AMD or Hygon only
  - either specific SMBUS presence or `X86_FEATURE_PROC_FEEDBACK`
  - readable MSR
  - non-zero sensitivity class code.
- If supported, it registers `amd_powersave_bias_target()` via `od_register_powersave_bias_handler()`.
- At runtime, the ondemand governor calls `amd_powersave_bias_target()` with a proposed next frequency. The handler:
  - reads actual/reference feedback counters for the policy CPU
  - rejects wrapped or zero-delta samples
  - computes a sensitivity score
  - compares that score to the governor’s `powersave_bias`
  - may clamp the next frequency to current, minimum, or the next lower table entry.
- Exit unregisters the bias handler.

## Dependencies
- Depends on `cpufreq_ondemand.h` and ondemand governor internals.
- Uses x86 MSR access and boot CPU feature detection.
- Uses cpufreq tables from the active policy.

## Integration points
- Hooks into the ondemand governor rather than registering a driver.
- Reads and writes no hardware frequency controls directly; it only influences the governor’s target selection.

## Risks
- Tightly coupled to ondemand governor internal data structures (`policy_dbs_info`, `dbs_data`, `od_dbs_tuners`).
- Feedback-counter wraparound and idle behavior are handled conservatively by freezing the current frequency, which may reduce responsiveness.
- If the policy lacks a frequency table, the handler becomes a no-op.

## Test/build signals
- Initialization success is the key build/runtime signal: the module registers only on supported hardware.
- `MODULE_DEVICE_TABLE(x86cpu, ...)` advertises the feature dependency.
- No standalone tests are present; behavior is observable through ondemand governor decisions.
