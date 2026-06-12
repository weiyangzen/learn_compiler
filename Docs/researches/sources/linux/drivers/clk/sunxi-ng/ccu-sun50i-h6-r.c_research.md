# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun50i-h6-r.c

## Purpose
This file implements the reduced-functionality R_CCU/PRCM clock controller used by the H6 and H616 always-on domain. It defines the low-power AR100, R-AHB, R-APB, timer, IR, 1-wire, UART, I2C, and RSB clocks plus the matching reset lines.

## Important APIs/Data Structures
- `struct ccu_div ar100_clk` and `r_apb2_clk` model muxed/divided roots with variable prediv support.
- `CLK_FIXED_FACTOR_HW(r_ahb_clk, ...)` derives `r-ahb` from `ar100`.
- Gate definitions such as `r_apb1_timer_clk` and mod clocks such as `ir_clk`/`w1_clk` represent the small peripheral tree.
- `sun50i_h6_r_ccu_clks[]` is the common clock registration list reused by both H6 and H616 variants.
- `sun50i_h6_r_hw_clks` and `sun50i_h616_r_hw_clks` differ in exported IDs, reflecting SoC-specific public clock contracts.
- `sun50i_h6_r_ccu_desc` and `sun50i_h616_r_ccu_desc` pair the common clock list with variant-specific hw-clk maps and reset tables.

## Control Flow
- Static tables define parents, variable predivs, gates, hw clock exports, and reset maps.
- `sun50i_h6_r_ccu_probe()` pulls the correct descriptor from `of_device_get_match_data()`, maps the MMIO resource, then delegates registration to `devm_sunxi_ccu_probe()`.
- The OF match table selects between `"allwinner,sun50i-h6-r-ccu"` and `"allwinner,sun50i-h616-r-ccu"`, allowing one driver to serve both PRCM layouts.

## Dependencies
- Uses Linux clock/provider, OF, module, and platform-device APIs.
- Depends on sunxi-ng clock primitives (`ccu_div.h`, `ccu_gate.h`, `ccu_mp.h`, `ccu_nm.h`) and shared CCU core/reset helpers.
- Includes `ccu-sun50i-h6-r.h` for local clock numbering.

## Integration Points
- Serves PRCM-domain consumers, especially always-on or low-power peripherals outside the main CCU.
- Connects DT compatibles for both H6 and H616 R-CCU nodes to the shared registration path.
- Provides reset-controller functionality alongside the clock provider through the shared descriptor.

## Risks
- Some definitions are explicitly derived from BSP sources or inferred from manuals, so hardware interpretation may be incomplete.
- The same underlying clock list feeds two different exported-clock maps; future divergence between H6 and H616 hardware could be easy to miss.
- Several blocks are marked unused or guessed, which raises confidence risk for less-common peripherals like 1-wire.

## Test/Build Signals
- Successful platform binding and `devm_sunxi_ccu_probe()` completion are the primary runtime signals.
- The dual-compatible OF table is an important build-time integration point for DT matching.
- Lack of probe-time fixups makes correctness mostly depend on the static register/bit descriptions and consumer behavior.
