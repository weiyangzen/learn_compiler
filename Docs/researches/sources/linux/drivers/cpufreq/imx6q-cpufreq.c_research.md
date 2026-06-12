# Research: sources/linux/drivers/cpufreq/imx6q-cpufreq.c

## Purpose
This file implements a dedicated cpufreq driver for i.MX6Q-family SoCs. It uses OPP tables plus explicit clock-parent and regulator sequencing to safely move between ARM frequencies, while also filtering unsupported OPPs based on fuse speed grading.

## Important APIs/Data Structures
- Global singleton state includes `arm_reg`, optional `pu_reg`, `soc_reg`, bulk `clks[]`, `cpu_dev`, `freq_table`, `max_freq`, `transition_latency`, and the per-OPP `imx6_soc_volt[]`.
- `imx6q_cpufreq_driver` is the cpufreq driver, using generic table verification, `imx6q_set_target`, `cpufreq_generic_get`, `imx6q_cpufreq_init`, `cpufreq_register_em_with_opp`, and `cpufreq_generic_suspend`.
- Fuse filtering helpers are `imx6q_opp_check_speed_grading()` and `imx6ul_opp_check_speed_grading()`, both of which disable unsupported OPPs through `dev_pm_opp_disable()`.

## Control Flow
- Probe locates CPU0, acquires the relevant bulk clocks based on SoC type, gets the ARM/SoC/optional PU regulators, and loads the OPP table from device tree.
- It then reads speed-grading information from either an nvmem cell or an OCOTP syscon regmap and disables OPPs that exceed the fused maximum speed for the specific i.MX6 variant.
- After confirming the remaining OPP count, probe initializes the cpufreq frequency table from OPPs, builds the SoC-voltage side table from `fsl,soc-operating-points` or defaults, computes aggregate transition latency from regulator ramp times, records the maximum suspend frequency, and registers the cpufreq driver.
- Frequency changes go through `imx6q_set_target()`: find the matching OPP voltage, raise SoC/PU/ARM voltages first when scaling up, reparent clocks to safe intermediate sources, optionally reprogram PLL1, set the ARM clock divider/rate, then lower voltages afterward when scaling down.
- `imx6q_cpufreq_init()` binds `policy->clk`, calls `cpufreq_generic_init()`, and sets `policy->suspend_freq = max_freq`.
- Remove unregisters the driver, frees the cpufreq table and OPP table, releases regulators, and puts the clocks.

## Dependencies
- Depends on cpufreq core helpers, the OPP framework, regulators, the clock framework, OF and nvmem support, and syscon/regmap fallback access to OCOTP fuses.
- The transition path assumes the documented i.MX6 clock tree with named clocks such as `pll1_sys`, `pll1_sw`, `step`, and `pll2_pfd2_396m`.

## Integration Points
- Registers as the `"imx6q-cpufreq"` cpufreq driver and exposes an energy model via `cpufreq_register_em_with_opp`.
- Integrates tightly with DT OPP data, optional `fsl,soc-operating-points`, and platform fuse data to ensure only legal frequencies are offered.
- Uses the cpufreq core's generic suspend helper and generic current-frequency getter through `policy->clk`.

## Risks
- Clock-parent switching order is delicate, especially on i.MX6UL/ULL where the flow differs from the other i.MX6 variants. Reordering can cause transient overclock/undervoltage conditions.
- Voltage rollback is incomplete on some failure paths: for example, a late clock-set failure restores ARM voltage but may leave SoC/PU rails elevated.
- The driver uses global singleton resources and assumes one DVFS domain anchored at CPU0.
- If DT voltage tuples do not match the OPP-derived frequency table, the fallback defaults may keep the platform running but with suboptimal or potentially overly conservative voltages.

## Test/Build Signals
- Build success requires cpufreq, OPP, regulator, clk, OF, and regmap/syscon support.
- Runtime signals include successful OPP parsing, informative fuse-speed filtering, populated cpufreq policy sysfs, and stable transitions across the full supported frequency range.
- Good regressions include each SoC-family clock path, OPP disabling from both nvmem and syscon sources, suspend/resume at `max_freq`, and injected regulator or clock failures in the target path.
