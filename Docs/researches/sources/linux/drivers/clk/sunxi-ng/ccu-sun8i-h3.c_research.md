# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-h3.c

## Purpose
This file implements the main CCU driver shared by the Allwinner H3 and H5 families. It defines PLLs, buses, module clocks, SoC-specific exported clock tables and reset maps, and probe logic that performs minimal hardware fixup plus CPU PLL notifier setup.

## Important APIs/Data Structures
- Clock definitions are mostly created with `SUNXI_CCU_*` macros, with notable top-level objects such as `pll_cpux_clk`, `ahb1_clk`, and `ahb2_clk`.
- `sun8i_h3_hw_clks` and `sun50i_h5_hw_clks` are separate onecell export tables because H5 extends the set of exposed clocks and resets.
- `sun8i_h3_ccu_resets[]` and `sun50i_h5_ccu_resets[]` capture variant-specific reset differences.
- `sun8i_h3_ccu_desc` and `sun50i_h5_ccu_desc` package the respective export tables and reset maps.
- `sun8i_h3_pll_cpu_nb` and `sun8i_h3_cpu_nb` implement safe CPU PLL rate-change sequencing.

## Control Flow
- Static initialization builds the shared clock tree, then two exported hardware tables, then two reset maps, then two CCU descriptors.
- `sun8i_h3_ccu_probe()` obtains the descriptor from OF match data, maps MMIO, forces the audio PLL 1x divider to `1`, and registers the descriptor through `devm_sunxi_ccu_probe()`.
- After successful registration, probe installs the PLL notifier and CPU mux notifier so CPU clock-rate changes gate/ungate the PLL and temporarily bypass through the oscillator.
- OF matching distinguishes `allwinner,sun8i-h3-ccu` from `allwinner,sun50i-h5-ccu`, but both use the same probe function and the same internal clock list.

## Dependencies
- Linux platform-driver, OF, clock-provider, and MMIO subsystems.
- sunxi-ng CCU helper headers for common clocks, resets, and notifiers.
- Local shared index definitions in `ccu-sun8i-h3.h`.

## Integration Points
- Exposes clocks and resets to H3/H5 peripheral drivers, including buses, USB, MMC, display, GPU, audio, and security blocks.
- Variant-specific export tables allow H5-only clocks such as the additional SCR reset/clock namespace to be advertised without duplicating the whole driver.
- CPU frequency and parent-switching logic relies on the notifier integration in this file.

## Risks
- The file services two SoC families using one shared internal clock list. A change that is valid for one family can accidentally affect the other if the descriptors are not kept aligned.
- As in the other CCU drivers, audio PLL behavior is simplified by forcing the 1x divider to `1`.
- The notifier objects manually mirror fields from `pll_cpux_clk` and `cpux_clk`; those copies must stay synchronized with the actual clock definitions.
- AHB2 has fixed predivider behavior layered on top of muxing, which is more error-prone than simple gate-only clocks if parent definitions change.

## Test/Build Signals
- Build signals include successful compilation of both descriptor variants and correct use of `CLK_NUMBER_H3` versus `CLK_NUMBER_H5`.
- Runtime signals include descriptor lookup from OF match data, MMIO mapping, audio PLL fixup, successful CCU registration, and successful notifier registration.
- Functional testing should include both H3 and H5 DTs to ensure the variant-specific export tables and resets remain correct.

