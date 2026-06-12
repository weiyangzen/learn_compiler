# Research: sources/linux/drivers/clk/actions/owl-s900.c

## Purpose
Defines the richest Actions Owl clock topology in this subset, covering the S900 CMU with additional assist/eDP/display, DDR, GPU, DMM, IMX, and expanded peripheral clocks plus a large reset map.

## Important APIs/Data Structures
- Root clocks: `core_pll_clk`, `dev_pll_clk`, `ddr_pll_clk`, `assist_pll_clk`, `audio_pll_clk`, `edp_pll_clk`, and others.
- Parent arrays for NOC, DMM, BISP, CSI, GPU, HDE, VCE, EDP, UART, sensor, and storage paths.
- Divider/factor tables: `nand_div_table`, `apb_div_table`, `usb3_mac_div_table`, `sd_factor_table`, `dmm_factor_table`, `noc_factor_table`, `bisp_factor_table`, etc.
- Aggregates: `s900_clks[]`, `s900_hw_clks`, `s900_resets[]`, `s900_clk_desc`.
- Probe/driver symbols: `s900_clk_probe()`, `s900_clk_driver`.

## Control Flow
The file statically encodes the CMU tree using the shared Owl macros, then exposes the tree through `s900_clks[]` and `s900_hw_clks`. Probe follows the same pattern as S700: initialize regmap, allocate an `owl_reset`, populate `rcdev` from `s900_resets`, register it, and finally register all clocks plus the OF provider via `owl_clk_probe()`. The driver is registered at core-init time for `"actions,s900-cmu"`.

## Dependencies
- Full Owl helper stack and reset-controller framework.
- Device tree binding IDs for the onecell array and reset map.
- Platform bus and regmap MMIO support.

## Integration Points
- Exports clocks to a broad set of multimedia and peripheral consumers: GPU core/mem/sys, DMM, IMX, eDP, USB, NAND, SD, UART, I2C, SPI, and sensor blocks.
- The reset map exposes many domain-specific reset lines from the same CMU node.
- Reuses composite clock helpers extensively, so behavior depends on lower-level mux/gate/factor/divider primitives.

## Risks
- Probe again ignores `owl_clk_regmap_init()` return value.
- The large static reset table and `clk_hw_onecell_data` mapping increase the chance of enum/table skew.
- Several clocks use fixed dividers or parentless gates for hardware-specific constructs; if hardware behavior changes, the static modeling may age poorly.

## Test/Build Signals
- Build signal is successful compilation of the large static arrays and helper macro expansions.
- Runtime signals include correct provider registration for `"actions,s900-cmu"` and working resets/clocks for the expanded multimedia topology.
