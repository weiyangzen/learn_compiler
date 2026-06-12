# Research: sources/linux/drivers/cpufreq/armada-37xx-cpufreq.c

## Purpose
`armada-37xx-cpufreq.c` programs Armada 37xx north-bridge DVFS and optional AVS hardware, creates runtime OPPs for the supported load levels, and then hands policy management off to the generic `cpufreq-dt` driver.

## Important APIs/data structures
- Hardware tables:
  - `avs_map[]` maps AVS codes to voltages.
  - `armada_37xx_dvfs[]` defines divider sets per base CPU frequency.
- `struct armada37xx_cpufreq_state`: global saved state for suspend/resume and child platform device.
- `struct armada_37xx_dvfs`: per-base-frequency divider and AVS configuration.
- Setup helpers:
  - `armada37xx_cpufreq_dvfs_setup()`
  - `armada37xx_cpufreq_avs_configure()`
  - `armada37xx_cpufreq_avs_setup()`
  - `armada37xx_cpufreq_enable_dvfs()`
  - `armada37xx_cpufreq_disable_dvfs()`

## Control flow
- `armada37xx_cpufreq_driver_init()` runs at `late_initcall()` after the clock driver is expected to exist.
- It locates required syscon regmaps for north-bridge clock, north-bridge PM, and optional AVS, disables DVFS, then:
  - reads CPU0’s clock topology
  - determines the matching `armada_37xx_dvfs` configuration from the parent clock rate
  - allocates global state
  - computes AVS voltage levels and writes AVS configuration if available
  - programs DVFS hardware load-level configuration
  - registers one OPP per load level with matching frequency and voltage.
- Once the hardware and OPP table are ready, it enables DVFS in hardware and registers a `"cpufreq-dt"` platform device with custom suspend/resume hooks.
- Suspend caches north-bridge registers; resume disables DVFS, restores the cached registers, and reenables dynamic mode last because that register gates writability.
- Exit unregisters the child platform device, disables DVFS, removes OPPs, and frees global state.

## Dependencies
- Syscon/regmap access, CPU clock framework, runtime OPP APIs, and local `cpufreq-dt.h`.
- Depends on `cpufreq-dt` for the actual cpufreq driver after the OPP/hardware groundwork is done.

## Integration points
- Integrates with the generic cpufreq-dt path by registering a `"cpufreq-dt"` platform device and supplying `suspend`/`resume` callbacks via `struct cpufreq_dt_platform_data`.
- Uses runtime-created OPPs instead of DT-authored static tables because divider/voltage mappings are derived from live hardware state.

## Risks
- The driver writes low-level north-bridge DVFS and AVS registers directly; sequencing mistakes could destabilize the CPU.
- AVS support is optional and partially heuristic, especially the minimum-voltage adjustments for 1000/1200 MHz systems.
- Cleanup relies on tracking the load-level index correctly when OPP registration fails mid-loop.

## Test/build signals
- `late_initcall()` placement is an explicit build/runtime signal that clock initialization order matters.
- Probe success requires matching syscon compatibles and CPU0 clock visibility.
- Failure paths log unsupported base frequency, invalid voltage table readings, and OPP registration errors.
