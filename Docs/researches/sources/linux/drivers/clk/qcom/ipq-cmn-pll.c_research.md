# Research: sources/linux/drivers/clk/qcom/ipq-cmn-pll.c

## Purpose
Implements the common PLL block used by several IPQ networking SoCs. It registers the CMN PLL itself plus a set of fixed-rate output clocks whose composition varies by SoC family.

## Important APIs/data structures
- `struct cmn_pll_fixed_output_clk` tables (`ipq5018_output_clks`, `ipq5424_output_clks`, `ipq6018_output_clks`, `ipq8074_output_clks`, `ipq9574_output_clks`) define exported clock IDs, names, and fixed rates.
- `struct clk_cmn_pll` stores the regmap-backed PLL HW.
- `clk_cmn_pll_ops` implements `recalc_rate`, `determine_rate`, and `set_rate` for the PLL parent clock.
- `ipq_cmn_pll_find_freq_index()` translates supported parent reference rates to hardware reference indices.
- `ipq_cmn_pll_register_clks()` creates a `clk_hw_onecell_data` container holding the PLL and its fixed outputs.

## Control flow
`ipq_cmn_pll_clk_probe()` enables runtime PM, creates PM clock handling, adds required `"ahb"` and `"sys"` clocks, resumes the device, then calls `ipq_cmn_pll_register_clks()`. Registration maps the MMIO block, creates a regmap, registers the CMN PLL clock, registers each fixed-rate child clock with the PLL as parent, publishes them through `devm_of_clk_add_hw_provider()`, and stores the `clk_hw_onecell_data` for removal. `clk_cmn_pll_set_rate()` performs the actual one-time hardware programming by writing reference-clock selection/divider fields, toggling reset, and polling for lock.

## Dependencies
- Runtime PM and PM clock helpers because the CMN PLL register block requires AHB and SYS clocks to be enabled during access.
- Common clock framework, regmap, delay/poll helpers, and DT binding clock ID headers for multiple IPQ families.
- Assigned-clock configuration from DT is expected to set the CMN PLL rate, documented in the comment as 12 GHz.

## Integration points
- Publishes `CMN_PLL_CLK` plus SoC-specific fixed outputs like `xo-24mhz`, `sleep-32khz`, Ethernet reference clocks, PCS clocks, PPE/NSS clocks, or bias clocks.
- Consumes one parent clock at DT parent index 0 and validates its rate against the supported hardware reference frequencies.
- Provides runtime suspend/resume hooks via `SET_RUNTIME_PM_OPS(pm_clk_suspend, pm_clk_resume, NULL)`.
- Stores non-devm fixed-rate children and explicitly unregisters them in `ipq_cmn_pll_clk_remove()`.

## Risks
- Parent-rate support is hardcoded; unsupported reference frequencies fail `determine_rate()` and `set_rate()`.
- The 96 MHz parent case has special divider programming in two registers, making it more fragile than the other reference rates.
- This file mixes devm-managed and manually unregistered clocks, so error and remove paths must stay aligned.
- The driver assumes the CMN PLL is configured once; repeated reconfiguration behavior is not a focus of the implementation.

## Test/build signals
- Build success requires all referenced DT binding headers and PM clock support.
- Probe success depends on PM clocks being obtainable as `"ahb"` and `"sys"`, runtime resume succeeding, regmap access working, provider registration succeeding, and PLL lock polling completing.
- Removal success is signaled by orderly unregister of all fixed-rate child clocks except the devm-managed CMN PLL clock.
