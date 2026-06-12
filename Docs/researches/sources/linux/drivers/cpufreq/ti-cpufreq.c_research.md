# Research: sources/linux/drivers/cpufreq/ti-cpufreq.c

## Purpose
This TI driver is an OPP capability filter. It reads SoC revision and efuse-derived speed-grade information, translates that into OPP `supported_hw` constraints and optional regulator naming, and then starts the generic `cpufreq-dt` driver.

## Important APIs/Data Structures
- `struct ti_cpufreq_soc_data` describes SoC-specific efuse/revision register layout, translation logic, regulator requirements, and quirks.
- `struct ti_cpufreq_data` stores CPU0’s device, the OPP node, syscon regmap, and the matched SoC data.
- The many `*_efuse_xlate()` helpers convert raw efuse encodings into bitmasks expected by `opp-supported-hw`.
- `ti_cpufreq_get_rev()` and `ti_cpufreq_get_efuse()` provide the two `supported_hw` dimensions used by the OPP framework.
- `ti_cpufreq_probe()` is the central setup path.

## Control Flow
- `ti_cpufreq_init()` machine-matches the current platform and registers a tiny platform device carrying the chosen `of_device_id` match entry as platform data.
- Probe gets CPU0 and its OPP description node; if OPP-v2 is absent it logs that `cpufreq-dt` will rely on legacy tables and skips the filtering step.
- With OPP-v2 present, probe resolves the syscon regmap, reads revision and efuse data, optionally supplies multi-regulator names, calls `dev_pm_opp_set_config()`, and finally registers `cpufreq-dt`.

## Dependencies
- Syscon/regmap infrastructure.
- OPP core.
- `sys_soc` helpers for K3 family detection.
- Generic `cpufreq-dt`.

## Integration Points
- The file binds many TI SoC compatibles to different efuse/revision decoders.
- It is the glue between TI-specific hardware identification and standard DT OPP filtering.
- Legacy quirks allow direct MMIO fallback when syscon layout does not match modern assumptions.

## Risks
- Correctness depends on per-SoC efuse translation functions and register offsets, so platform additions are detail-sensitive.
- Some backward-compatibility paths fall back to hard-coded physical MMIO addresses, which are less robust than phandle-based syscon use.
- The driver does not own the actual frequency-switching path; any mismatch between filtered OPPs and DT contents will surface later inside `cpufreq-dt`.

## Test/Build Signals
- Entered through `module_init(ti_cpufreq_init)` with the main driver built via `builtin_platform_driver`.
- Positive signals are successful syscon lookup, valid revision/efuse parsing, successful `dev_pm_opp_set_config()`, and `cpufreq-dt` instantiation.
- Important failure signals include missing OPP-v2/syscon data and regmap read failures on the selected SoC path.
