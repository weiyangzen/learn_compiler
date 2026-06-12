# Research: sources/linux/drivers/cpufreq/sti-cpufreq.c

## Purpose
This file is an STMicroelectronics OPP-selection front-end. It reads SoC process/substrate/version information from syscon registers, programs OPP matching constraints, and then hands actual frequency management off to the generic `cpufreq-dt` driver.

## Important APIs/Data Structures
- Global `ddata` holds CPU0’s device plus `syscfg` and `syscfg_eng` regmaps.
- `sti_stih407_dvfs_regfields[]` describes the bitfields used to read process code and substrate information.
- `sti_cpufreq_set_opp_info()` builds `supported_hw[]` and `prop_name` for `dev_pm_opp_set_config()`.
- `sti_cpufreq_fetch_major()`, `sti_cpufreq_fetch_minor()`, and `sti_cpufreq_fetch_regmap_field()` are the raw metadata readers.

## Control Flow
- `sti_cpufreq_init()` first gates execution to compatible machines.
- It fetches CPU0’s device, checks for `operating-points-v2`, resolves syscon regmaps, and tries to derive pcode, major, minor, and substrate values.
- On success it applies the OPP configuration and then unconditionally registers a synthetic `cpufreq-dt` platform device.
- If metadata lookup fails, it logs that voltage scaling is skipped and still registers `cpufreq-dt`, allowing frequency control without the extra filtering.

## Dependencies
- Device tree matching and phandle lookup.
- Regmap and syscon frameworks.
- OPP core via `dev_pm_opp_set_config()`.
- Generic `cpufreq-dt` for the real policy driver.

## Integration Points
- Consumes DT properties `st,syscfg`, `st,syscfg-eng`, and `operating-points-v2`.
- Produces OPP constraints for CPU0, then instantiates `cpufreq-dt`.
- Machine gating is based on `of_machine_is_compatible()` rather than a dedicated platform device probe.

## Risks
- The file uses a global singleton data structure and assumes CPU0 is representative.
- It falls back to default version/process values aggressively, which preserves bootability but may overexpose or underexpose OPPs.
- `platform_device_register_simple("cpufreq-dt", ...)` is not checked for failure in the success path.

## Test/Build Signals
- Entered through `module_init(sti_cpufreq_init)`.
- Positive signals are successful syscon reads, a successful `dev_pm_opp_set_config()`, and registration of the `cpufreq-dt` child device.
- Build/runtime coverage is tied to the compatible strings `st,stih407`, `st,stih410`, and `st,stih418`.
