# Research: sources/linux/drivers/cpufreq/imx-cpufreq-dt.c

## Purpose
This file is an NXP i.MX platform wrapper around the generic `cpufreq-dt` driver. It reads SoC speed-grading fuses, constrains supported OPPs accordingly, and for i.MX7ULP provides intermediate-clock callbacks needed by the generic driver.

## Important APIs/Data Structures
- Global state includes `cpufreq_dt_pdev`, `cpu_dev`, and `cpufreq_opp_token` tracking the registered `cpufreq-dt` instance and supported-hardware OPP filter.
- `imx7ulp_clks[]` and `enum IMX7ULP_CPUFREQ_CLKS` describe the clocks needed for intermediate switching on i.MX7ULP.
- `imx7ulp_data` is a `struct cpufreq_dt_platform_data` supplying `target_intermediate` and `get_intermediate`.
- The platform driver is `imx_cpufreq_dt_driver` with probe/remove only.

## Control Flow
- Probe starts by getting CPU0's device and refusing to continue unless the CPU node exposes `cpu-supply`, which indicates regulator-backed DVFS support.
- On i.MX7ULP, probe acquires a bulk set of clocks, registers a `cpufreq-dt` platform device with `imx7ulp_data`, and stops there.
- On other supported i.MX systems, probe reads the `speed_grade` nvmem cell, decodes speed-grade and market-segment bits with SoC-specific masks, normalizes early unfused sample values, then calls `dev_pm_opp_set_supported_hw()` with the resulting bitmasks.
- After the supported-hardware filter is installed, probe registers an ordinary `cpufreq-dt` platform device so the generic driver can build its OPP-backed cpufreq policy.
- `imx7ulp_target_intermediate()` temporarily re-parents clocks to the FIRC path and selects the proper ARM parent for frequencies above or below the max-run threshold.
- Remove unregisters the `cpufreq-dt` platform device and either drops the supported-hardware token or releases the bulk clocks.

## Dependencies
- Depends on the generic `cpufreq-dt` support and its platform-data contract in `cpufreq-dt.h`.
- Uses nvmem cells, OPP core supported-hardware filtering, bulk clock APIs, OF machine matching, and standard platform-device registration.

## Integration Points
- This file does not expose its own cpufreq driver; it instantiates and configures `cpufreq-dt` as the real cpufreq provider.
- OPP filtering is the critical integration point with device tree OPP tables, allowing a single DT to describe multiple fuse-binned SKUs.
- For i.MX7ULP, the intermediate-clock callbacks integrate with the cpufreq core's intermediate-frequency transition support through `cpufreq-dt`.

## Risks
- The probe assumes the `speed_grade` cell exists and is readable on non-i.MX7ULP systems; fuse-description mismatches will block cpufreq initialization.
- Incorrect speed-grade/market-segment mask handling can expose illegal OPPs or hide valid ones across SoC variants.
- The file keeps global singleton state (`cpufreq_dt_pdev`, `cpu_dev`, token) and is written for one CPU DVFS domain instance.
- On i.MX7ULP, clock reparenting order is platform-critical; changing it risks transient illegal parent/rate combinations.

## Test/Build Signals
- Build success requires `cpufreq-dt`, OPP, nvmem, and clk support.
- Runtime signals include successful `cpufreq-dt` platform-device creation, expected fuse-bin logging, and OPP filtering that matches the target SKU.
- Good regressions include i.MX7ULP intermediate transitions, early-sample fuse values, and failure paths for missing `cpu-supply` or unreadable nvmem cells.
