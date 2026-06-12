# Research: sources/linux/drivers/cpufreq/longrun.c

## Purpose
This file implements cpufreq support for Transmeta Crusoe/Efficeon LongRun processors. Instead of choosing from a static frequency table, it manages a policy window and operating mode through LongRun-specific MSRs.

## Important APIs/data structures
- Global `longrun_low_freq` and `longrun_high_freq` capture the hardware frequency range needed to convert between cpufreq kHz values and LongRun percentage controls.
- Main logic lives in `longrun_get_policy()`, `longrun_set_policy()`, `longrun_determine_freqs()`, and `longrun_get()`.
- `struct cpufreq_driver longrun_driver` uses `.setpolicy` rather than `.target_index`.

## Control flow
- `longrun_init()` matches Transmeta CPUs with `X86_FEATURE_LONGRUN` and registers the driver.
- `longrun_cpu_init()` only accepts CPU0, determines low/high frequencies, fills `policy->cpuinfo`, and reads current firmware policy via `longrun_get_policy()`.
- `longrun_set_policy()` converts requested `policy->min`/`policy->max` into percentage boundaries, updates `MSR_TMTA_LONGRUN_FLAGS` for performance vs powersave mode, and programs `MSR_TMTA_LONGRUN_CTRL`.
- `longrun_determine_freqs()` first prefers the LongRun Table Interface MSRs; if unavailable, it derives low frequency heuristically from current percentage/frequency readings and the known high frequency.
- `longrun_exit()` just unregisters the driver.

## Dependencies
- x86 MSR and CPUID support, `cpu_khz`, cpufreq core policy helpers, and Transmeta-specific feature bits.
- No platform device or device tree layer is involved.

## Integration points
- Integrates with cpufreq as a policy-setting driver rather than a frequency-table driver.
- Uses `cpufreq_verify_within_cpu_limits()` and exposes `.get` via a Transmeta CPUID leaf.

## Risks
- The heuristic low-frequency calculation can fail when observed percentages are degenerate or implausible.
- Single-CPU-only behavior is hardcoded.
- The driver relies on firmware/microcode semantics for LongRun percentages, so incorrect conversion math would skew both policy and reporting.

## Test/build signals
- Build/runtime gating is minimal but explicit: CPU feature match and CPU0-only init.
- Debug logging around MSR contents, percentages, and derived low/high frequencies is the main validation aid.
- The dual-path `longrun_determine_freqs()` logic is the most important branch to exercise.
