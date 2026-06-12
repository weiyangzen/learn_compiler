# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-de2.c

## Purpose
This file implements a standalone CCU for Allwinner display-engine generations DE2/DE3/DE33. Instead of the SoC-wide clock tree, it focuses on display-engine local bus gates, mixer/writeback/rotation clocks, per-block divisors, reset maps, and per-SoC export descriptors for several related display blocks.

## Important APIs/Data Structures
- Gate and divider clocks such as `bus_mixer0_clk`, `mixer0_clk`, `mixer0_div_clk`, and the A83T-specific divider variants rooted at `pll-de`.
- `sun8i_de2_ccu_clks[]` is the common internal list containing all possible clock objects used across the supported variants.
- Multiple `struct clk_hw_onecell_data` instances (`sun8i_a83t_de2_hw_clks`, `sun8i_h3_de2_hw_clks`, `sun8i_v3s_de2_hw_clks`, `sun50i_a64_de2_hw_clks`) encode SoC-specific exported subsets.
- Multiple reset maps capture variant-specific reset layouts and shared-reset quirks, especially where mixer and writeback share a line.
- Several `struct sunxi_ccu_desc` objects bind a specific exported clock table and reset map to each compatible.

## Control Flow
- Static initialization defines a superset of bus gates, module gates, divider clocks, hardware export tables, reset maps, and per-compatible descriptors.
- `sunxi_de2_clk_probe()` looks up the right descriptor from OF match data, maps the register block, and acquires external prerequisite resources: `"bus"` clock, `"mod"` clock, and the block reset control.
- Probe enables the bus clock, then the module clock, then deasserts reset so the DE register window becomes accessible.
- For the H616 DE33 compatible, probe additionally writes two undocumented initialization values to offsets `0x24` and `0x28`.
- Finally it calls `devm_sunxi_ccu_probe()`. On failure after resource enablement, it unwinds by reasserting reset and disabling the clocks.

## Dependencies
- Linux clock framework, reset framework, OF/platform infrastructure, and MMIO helpers.
- sunxi-ng CCU helpers from `ccu_common.h`, `ccu_div.h`, `ccu_gate.h`, and `ccu_reset.h`.
- Local indices from `ccu-sun8i-de2.h`.

## Integration Points
- Matches multiple compatibles covering A83T, H3, R40, V3s, A64, H5, H6, and H616 display-engine clock blocks.
- Depends on parent clocks named `"bus"` and `"mod"` provided by the larger SoC CCU.
- Exposes DE-local clocks and resets to display-engine drivers such as mixers, writeback, and rotation blocks.
- The A83T variant explicitly uses `pll-de` as the divider parent, linking it back to the main A83T CCU.

## Risks
- This driver has a wider matrix of variants than the main CCU files, so descriptor selection and exported subset alignment are easy places for regressions.
- Shared reset-line comments indicate some resources cannot be independently reset; consumers must tolerate that coarse granularity.
- The DE33 initialization writes are marked as "unknown" registers, which is a long-term maintenance risk because the rationale is incomplete.
- Resource sequencing is mandatory: touching registers before both parent clocks are enabled and reset is deasserted would fail.

## Test/Build Signals
- Build signals include successful compilation of all variant descriptors and reset maps and correct use of `CLK_NUMBER_WITH_ROT`/`CLK_NUMBER_WITHOUT_ROT`.
- Runtime signals include successful parent clock acquisition, enable sequencing, reset deassertion, optional DE33 init writes, and successful `devm_sunxi_ccu_probe()`.
- Error-path validation matters here because the probe function has explicit unwind logic for partially enabled resources.

