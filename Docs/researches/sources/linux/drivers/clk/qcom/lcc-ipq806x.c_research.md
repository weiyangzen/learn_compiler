# Research: sources/linux/drivers/clk/qcom/lcc-ipq806x.c

## Purpose
Implements the LPASS clock controller for IPQ806x. It provides PLL4-derived MI2S, PCM, SPDIF, and AHBIX clocks plus one PCM reset line for audio-related hardware.

## Important APIs/data structures
- `struct clk_pll pll4` and `pll4_config` define the local LPASS PLL source.
- Multiple `struct clk_rcg`, `struct clk_branch`, `struct clk_regmap_div`, and `struct clk_regmap_mux` instances build MI2S, PCM, and SPDIF trees from PLL4 or PXO.
- `lcc_ipq806x_clks[]` exports all registered clocks.
- `lcc_ipq806x_resets[]` defines `LCC_PCM_RESET`.
- `lcc_ipq806x_desc` aggregates clocks, resets, and regmap configuration.

## Control flow
The file statically defines the full clock tree. `lcc_ipq806x_probe()` maps the register space with `qcom_cc_map()`, reads register `0x0` to see whether PLL4 has already been configured, programs PLL4 with `clk_pll_configure_sr()` if needed, force-selects PLL4 on the LPASS primary PLL mux by writing `0xc4 = 0x1`, and registers the controller with `qcom_cc_really_probe()`.

## Dependencies
- Qualcomm common clock helpers for PLLs, RCGs, branches, muxes, dividers, resets, and regmap-backed registration.
- DT binding clock IDs from `qcom,lcc-ipq806x.h`.
- Parent clocks `"pxo"`/`"pxo_board"` and `"pll4_vote"` as firmware-visible sources.

## Integration points
- Exposes audio interface clocks for MI2S, PCM, and SPDIF plus the AHBIX interconnect clock.
- Exposes one reset line for PCM.
- Relies on bootloader state only as an optimization; if unconfigured, the driver initializes PLL4 itself.

## Risks
- The probe path directly writes a mux select register and conditionally programs PLL4, so assumptions about bootloader state are important.
- Frequency tables are detailed and long; transcription errors would affect exact audio sample-clock generation.
- Reset coverage is minimal relative to the number of clocks, so consumer expectations about reset ownership must match this design.

## Test/build signals
- Build success requires the IPQ806x DT binding and Qualcomm PLL/RCG helpers.
- Runtime success requires regmap mapping, optional PLL configuration, LPASS primary-mux selection, and successful common probe.
- Functional validation is whether exposed audio clocks hit expected rates and the PCM reset is visible to consumers.
