# Research: sources/linux/drivers/clk/actions/owl-s700.c

## Purpose
Defines the Actions Semi S700 clock tree and reset map, including additional display, USB, sensor, GPU, and NOC-related clocks relative to S500.

## Important APIs/Data Structures
- PLL roots: `clk_core_pll`, `clk_dev_pll`, `clk_ddr_pll`, `clk_cvbs_pll`, `clk_audio_pll`, `clk_ethernet_pll`.
- Parent arrays for CPU/NOC/CSI/GPU/LCD/I2S paths.
- Rate tables: `sd_factor_table`, `lcd_factor_table`, `hdmia_div_table`, `rmii_div_table`, `de_factor_table`, `hde_factor_table`.
- Registration tables: `s700_clks[]`, `s700_hw_clks`, `s700_resets[]`, `s700_clk_desc`.
- Probe/driver symbols: `s700_clk_probe()`, `s700_clk_driver`, `core_initcall`.

## Control Flow
The file statically describes the S700 topology using Owl helper macros: root PLLs feed muxes, which feed dividers/factors/composite clocks and simple gates. The `s700_clks[]` array captures every clock instance for regmap injection, while `s700_hw_clks` exposes selected outputs through the onecell provider. Probe mirrors S500: initialize regmap, allocate/reset-controller state, register resets, then call `owl_clk_probe()`. A comment notes reset registration should eventually move into common code once all Owl SoCs support it.

## Dependencies
- Shared Owl helper objects and the reset-controller framework.
- Device tree compatibility `"actions,s700-cmu"`.
- Clock and reset ID bindings consumed by the public `s700_hw_clks` and `s700_resets` arrays.

## Integration Points
- Publishes clocks for CPU, NOC, GPU3D, LCD, HDMI audio, USB2/USB3 pieces, sensors, and peripheral buses.
- Reuses generic fixed-factor and composite helpers for many peripheral clocks.
- Installs reset lines for display, camera, serial, SPI/I2C, GPIO, and audio domains.

## Risks
- Like S500, probe ignores `owl_clk_regmap_init()` failure.
- The file includes many gate-no-parent clocks, which simplifies modeling but can hide upstream dependencies from clock consumers.
- `s700_hw_clks` and `s700_clks[]` must stay aligned with binding enums and internal object declarations; this file is large enough that drift is plausible.

## Test/Build Signals
- Build signal is successful compile of the S700 topology and public clock/reset tables.
- Runtime signals include platform probe success, clock provider availability, and correct reset-controller registration.
