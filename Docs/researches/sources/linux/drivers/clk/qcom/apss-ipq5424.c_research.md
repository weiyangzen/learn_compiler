# Research: sources/linux/drivers/clk/qcom/apss-ipq5424.c

## Purpose
This driver implements the IPQ5424 APSS clock controller, covering both the CPU APSS clock path and the L3 clock path. It packages PLLs, root clock generators, critical branches, and an interconnect clock mapping into a `qcom_cc` provider.

## Important APIs/Data Structures
- `ipq5424_apss_pll` and `ipq5424_l3_pll` are `struct clk_alpha_pll` instances with Huayra-2290 register layout.
- `apss_silver_clk_src` and `l3_clk_src` are `struct clk_rcg2` roots with frequency tables for CPU and L3 operation.
- `apss_silver_core_clk` and `l3_core_clk` are critical `clk_branch` outputs.
- `apss_ipq5424_clks[]` indexes all exported clocks using the APSS dt-binding IDs.
- `ipa5424_apss_plls[]`, `ipa5424_apss_driver_data`, and `apss_ipq5424_desc` package the clock controller for `qcom_cc_probe()`.
- `icc_ipq5424_cpu_l3[]` maps `MASTER_CPU` to `SLAVE_L3` through `L3_CORE_CLK`.

## Control Flow
The file is almost entirely static data. Probe simply calls `qcom_cc_probe(pdev, &apss_ipq5424_desc)`. The descriptor supplies the regmap configuration, the exported clock table, the list of alpha PLLs that must be configured, and one interconnect hardware mapping. The root clock generators use fixed frequency tables pointing at either the XO, a clock reference input, or one of the local PLLs, while the downstream branch clocks are marked critical and propagate rate changes upward.

## Dependencies
- Qualcomm common clock controller framework via `common.h` and `qcom_cc_probe()`.
- Qualcomm alpha PLL, branch, RCG, and regmap helper code.
- DT bindings from `qcom,apss-ipq.h` and `qcom,ipq5424.h`.
- Interconnect support through `interconnect-provider.h` and `icc_sync_state`.

## Integration Points
- Consumes DT-provided XO and clock-reference parents.
- Exports APSS and L3 clocks using the qcom CC descriptor model rather than ad hoc registration.
- Integrates directly with the interconnect framework so CPU-to-L3 bandwidth nodes can use the same controller state.
- Depends on the APSS PLL support selected in Kconfig, but locally defines the two PLL instances that belong to this controller block.

## Risks
- `enable_reg` for `ipq5424_l3_pll` is set to `0x0` even though the PLL offset is `0x10000`; that is consistent with how alpha PLL helpers interpret offsets, but it is subtle and easy to misread during maintenance.
- Several identifiers are spelled `ipa5424` instead of `ipq5424`; this is only cosmetic in C names but can obscure grep-based maintenance.
- All frequencies are table-driven and fixed in-source, so adding new OPPs or firmware speed bins requires code updates rather than DT-only changes.

## Test/Build Signals
- Built by `CONFIG_IPQ_APSS_5424`, which selects `CONFIG_IPQ_APSS_PLL`.
- Uses the standard `qcom_cc_probe()` pattern with `.sync_state = icc_sync_state`, signaling integration with both clock and interconnect subsystems.
- No tests are embedded; successful registration of clock IDs and the single ICC edge are the visible build/runtime signals.
