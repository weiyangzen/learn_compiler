# Research: sources/linux/drivers/clk/qcom/apss-ipq-pll.c

## Purpose
This driver provides the APSS PLL clock source for several IPQ SoC families. It abstracts multiple Qualcomm alpha PLL variants behind one OF-matched platform driver and exports the CPU PLL as a clock provider.

## Important APIs/Data Structures
- `ipq_pll_huayra`, `ipq_pll_stromer`, and `ipq_pll_stromer_plus` are the reusable PLL instances for different hardware families.
- `alpha_pll_config` tables (`ipq5018_pll_config`, `ipq5332_pll_config`, `ipq6018_pll_config`, `ipq8074_pll_config`, `ipq9574_pll_config`) define per-SoC programming values.
- `struct apss_pll_data` couples a PLL type, a `struct clk_alpha_pll`, and its configuration table.
- `apss_ipq_pll_probe()` selects the matched `apss_pll_data`, configures the PLL through the correct helper, registers it, and exports it.

## Control Flow
Probe maps the MMIO resource, creates a regmap, and reads the per-compatible `apss_pll_data` from `of_device_get_match_data()`. It then dispatches configuration based on `pll_type`: `clk_alpha_pll_configure()` for Huayra, `clk_stromer_pll_configure()` for Stromer and Stromer Plus. After configuration it registers the selected regmap-backed clock and publishes it as an OF clock provider. The match table drives all SoC variation; the probe path itself stays uniform.

## Dependencies
- Qualcomm alpha PLL framework from `clk-alpha-pll.h`.
- OF matching for `qcom,ipq5018-a53pll`, `qcom,ipq5332-a53pll`, `qcom,ipq6018-a53pll`, `qcom,ipq8074-a53pll`, and `qcom,ipq9574-a73pll`.
- A parent firmware clock named `xo`.
- Build gated by `CONFIG_IPQ_APSS_PLL`.

## Integration Points
- Supplies the CPU PLL consumed by APSS controller drivers such as `apss-ipq5424.c` and `apss-ipq6018.c`.
- Consolidates several IPQ families under one driver by making SoC selection entirely data-driven through the OF match table.
- Exports a single hardware clock per node using the OF provider framework.

## Risks
- The same static PLL objects are reused for multiple compatibles; that is fine for one instance per SoC but would complicate any multi-instance hardware arrangement.
- Probe silently assumes the `pll_type` cases are exhaustive; an unexpected enum value would skip configuration and still attempt registration.
- The IPQ9574 compatible uses `a73pll` naming while the internal clock name remains `a53pll`, which can be surprising when tracing providers.

## Test/Build Signals
- Built by `CONFIG_IPQ_APSS_PLL`.
- Straightforward `platform_driver` plus OF match flow with no optional fallback beyond rejecting missing match data.
- No tests are embedded; successful export of the PLL provider and subsequent APSS consumer probing are the main validation signals.
