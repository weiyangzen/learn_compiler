# Research: sources/linux/drivers/clk/tegra/clk-tegra124-dfll-fcpu.c

## Purpose
Implements the platform driver that prepares DFLL-based CPU frequency scaling data for Tegra114, Tegra124, and Tegra210. It selects speedo/process-specific CVB tables, derives voltage alignment data, installs CPU OPPs, and registers the DFLL CPU clock control block with the generic Tegra DFLL layer.

## Important APIs/Data Structures
- `struct dfll_fcpu_data`: per-SoC bundle of:
  - `cpu_max_freq_table`
  - `cpu_cvb_tables`
  - their respective sizes
- Large static CVB/max-frequency tables:
  - `tegra114_cpu_max_freq_table[]`, `tegra114_cpu_cvb_tables[]`
  - `tegra124_cpu_max_freq_table[]`, `tegra124_cpu_cvb_tables[]`
  - `tegra210_cpu_max_freq_table[]`, `tegra210_cpu_cvb_tables[]`
- Match table `tegra124_dfll_fcpu_of_match[]` selects one of the above bundles by DT compatible string.
- Helper functions:
  - `get_alignment_from_dt()`
  - `get_alignment_from_regulator()`
  - `tegra124_dfll_fcpu_probe()`
  - `tegra124_dfll_fcpu_remove()`

## Control Flow
- On probe, the driver fetches SoC-specific `dfll_fcpu_data` from the OF match entry.
- It reads CPU characterization data from global fuse-derived `tegra_sku_info`: `cpu_process_id`, `cpu_speedo_id`, and `cpu_speedo_value`.
- It validates `speedo_id` against the SoC max-frequency table and allocates `struct tegra_dfll_soc_data`.
- It resolves CPU0’s device with `get_cpu_device(0)`.
- Voltage alignment data comes from one of two paths:
  - if `nvidia,pwm-to-pmic` is present, `get_alignment_from_dt()` reads `nvidia,pwm-voltage-step-microvolts` and `nvidia,pwm-min-microvolts`
  - otherwise `get_alignment_from_regulator()` queries the `vdd-cpu` regulator for base voltage and linear step
- It sets `soc->max_freq` from the speedo-indexed max-frequency table and calls `tegra_cvb_add_opp_table()` to synthesize OPPs from the selected CVB tables and alignment data.
- If OPP setup succeeds, it calls `tegra_dfll_register(pdev, soc)`. On failure, it removes the OPP table.
- On remove, it calls `tegra_dfll_unregister()` and tears down the OPP table with `tegra_cvb_remove_opp_table()`.
- PM hooks delegate to generic Tegra DFLL runtime/system suspend helpers.

## Dependencies
- Tegra fuse/SKU data via `soc/tegra/fuse.h`.
- Generic DFLL infrastructure from `clk-dfll.h`.
- CVB/OPP helpers from `cvb.h`.
- Linux regulator, CPU device, OF match, and platform driver frameworks.

## Integration Points
- Binds to DT compatibles in `tegra124_dfll_fcpu_of_match[]` and is registered as a builtin platform driver named `tegra124-dfll`.
- Consumes CPU clock/reset infrastructure and OPP framework prepared elsewhere in the Tegra clock stack.
- Bridges hardware characterization fuses to the generic `tegra_dfll_register()` flow by constructing the SoC-specific `tegra_dfll_soc_data`.

## Risks
- The file depends on accurate `tegra_sku_info`; unknown `speedo_id` aborts probe.
- CVB tables are large, hard-coded policy data. Errors there would miscompute voltages or max frequencies with no local sanity model beyond OPP registration failures.
- Regulator-derived alignment assumes a linear regulator interface; non-linear regulator behavior could make `regulator_get_linear_step()` unsuitable.
- Probe partially allocates OPP data before DFLL registration, so failure handling must remain paired; this file does remove OPPs on the error path.

## Test/Build Signals
- Build signal is successful linkage against DFLL and CVB helper layers.
- Probe-time diagnostics explicitly report unknown speedo IDs, missing CPU0, OPP table failures, and regulator lookup failures.
- Successful runtime signal is DFLL platform-driver probe completion with an installed CPU OPP table and working DFLL PM callbacks.
