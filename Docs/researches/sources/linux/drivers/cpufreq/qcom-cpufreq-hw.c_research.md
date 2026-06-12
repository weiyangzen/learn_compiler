# Research: sources/linux/drivers/cpufreq/qcom-cpufreq-hw.c

## Purpose
- Drives Qualcomm hardware-managed DVFS blocks that expose frequency LUTs and performance-state registers per domain.
- Builds cpufreq tables from hardware LUTs and optionally integrates interconnect-aware OPP voltage/bandwidth scaling.

## Important APIs/Data Structures
- `struct qcom_cpufreq_soc_data`: register layout per hardware generation.
- `struct qcom_cpufreq_data`: per-domain mapped registers, LMh throttle state, and exported clock handle.
- `qcom_cpufreq_hw_read_lut()`, `qcom_cpufreq_hw_target_index()`, `qcom_lmh_dcvs_notify()`, and `qcom_cpufreq_hw_driver_probe()`.
- Global `qcom_cpufreq` bundle holding domain data and the matched register layout.

## Control Flow
- The platform probe reads reference clocks, checks ICC paths, maps each domain's MMIO region, registers one synthetic clock per domain, and registers the cpufreq driver.
- Per-policy init resolves the CPU's `qcom,freq-domain`, validates that the hardware block is enabled, collects related CPUs, reads the domain LUT into a cpufreq table, enables/updates OPPs, and optionally installs LMh throttling IRQ/polling support.
- Normal transitions write the requested performance-state index to the hardware register and optionally adjust bandwidth through OPP/ICC.
- If LMh throttling is present, IRQ and delayed-work polling keep `arch_update_hw_pressure()` synchronized with the hardware-throttled floor.

## Dependencies
- Device tree phandles for `qcom,freq-domain`.
- OPP, interconnect, and common clock frameworks.
- Optional LMh interrupt routing and hardware-pressure reporting.

## Integration Points
- Registers as `"qcom-cpufreq-hw"` and also publishes clock providers for each domain.
- Uses `cpufreq_register_em_with_opp` and software boost support.
- Treats the cpufreq policy as cooling-capable and per-policy-governor capable.

## Risks
- The design depends on exact LUT/register semantics; SoC-specific offset mismatches would corrupt domain programming.
- The file mixes devm-managed probe resources with per-policy manual allocations, so ownership boundaries are subtle.
- The `cpu_exit()` path frees `data`, even though the probe stores domain objects in a shared global array, which is worth reviewing for lifetime assumptions.

## Test/Build Signals
- `postcore_initcall(qcom_cpufreq_hw_init)` registers the platform driver early.
- Runtime logs flag invalid OPP tables, domain-enable failures, LUT parsing problems, and LMh IRQ registration issues.
- Successful probe ends with cpufreq driver registration plus per-domain clock-provider registration.
