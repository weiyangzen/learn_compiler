# Research: sources/linux/drivers/cpufreq/sh-cpufreq.c

## Purpose
- Implements cpufreq for SuperH CPUs using the legacy SH clock framework.
- Supports both explicit clock frequency tables and fallback rate-rounding behavior.

## Important APIs/Data Structures
- Per-CPU `sh_cpuclk`.
- `struct cpufreq_target`: bundles a policy and requested frequency for `work_on_cpu()`.
- `sh_cpufreq_target()`, `__sh_cpufreq_target()`, and `sh_cpufreq_verify()`.

## Control Flow
- Module init registers the `"sh"` cpufreq driver.
- `sh_cpufreq_cpu_init()` gets the `"cpu_clk"` clock for the target CPU and either exposes the clock's built-in frequency table or computes min/max using `clk_round_rate()`.
- `sh_cpufreq_target()` dispatches to the policy CPU with `work_on_cpu()`, where `__sh_cpufreq_target()` rounds the requested rate, checks policy limits, wraps `clk_set_rate()` with cpufreq transition notifications, and returns.
- Exit releases the per-CPU clock.

## Dependencies
- SH-specific clock framework structures.
- CPU-hotplug/device helpers and `work_on_cpu()` for CPU-local clock operations.

## Integration Points
- Registers as `"sh"`.
- Uses the legacy `.target` callback rather than `.target_index`.

## Risks
- The code path without a frequency table relies entirely on `clk_round_rate()`, so policy semantics depend on clock-driver behavior.
- The file declares `DEFINE_PER_CPU(struct clk, sh_cpuclk)` but assigns pointer-returned clocks into that path, so the storage model is subtle and worth maintaining carefully.

## Test/Build Signals
- Module init prints `"SuperH CPU frequency driver."`.
- `CPUFREQ_NO_AUTO_DYNAMIC_SWITCHING` limits automatic governor usage.
