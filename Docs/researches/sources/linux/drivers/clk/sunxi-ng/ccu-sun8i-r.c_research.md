# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-r.c

## Purpose
This file implements the reduced-function "R" or PRCM CCU used in the always-on/power-management domain of several Allwinner SoCs. It defines the AR100 clock root, low-speed buses, APB0 gates, an IR module clock with variant-specific parenting, reset mappings, and per-SoC descriptors for A83T, H3, and A64 style PRCM blocks.

## Important APIs/Data Structures
- `ar100_clk` is a divider+mux clock with variable predivider support over low-speed and peripheral parents.
- `ahb0_clk` is a fixed-factor child of `ar100`, and `apb0_clk` is a simple divider from `ahb0`.
- `apb0_gate_parent[]` is intentionally non-const so A83T can redirect the exported IR clock implementation without duplicating all gate parents.
- Two IR implementations exist: generic `ir_clk` using string parents and A83T-specific `a83t_ir_clk` using `clk_parent_data` and a fixed predivider on IOSC.
- `sun8i_r_ccu_clks[]`, the three `clk_hw_onecell_data` tables, the reset maps, and the per-SoC `sunxi_ccu_desc` instances make up the provider registration data.

## Control Flow
- Static initialization builds the PRCM clock tree, including the alternate A83T IR path, then defines export tables and reset maps for each supported SoC family.
- `sun8i_r_ccu_probe()` selects the right descriptor from OF match data, maps the MMIO resource, and registers the provider via `devm_sunxi_ccu_probe()`.
- There are no extra probe-time register fixups or notifier registrations; variant handling is encoded almost entirely in descriptor selection.

## Dependencies
- Linux clock-provider, OF, platform-driver, and module support.
- sunxi-ng CCU helpers from `ccu_common.h`, `ccu_reset.h`, `ccu_div.h`, `ccu_gate.h`, `ccu_mp.h`, and `ccu_nm.h`.
- Local indices from `ccu-sun8i-r.h`.

## Integration Points
- Matches `allwinner,sun8i-a83t-r-ccu`, `allwinner,sun8i-h3-r-ccu`, and `allwinner,sun50i-a64-r-ccu`.
- Provides clocks and resets for always-on peripherals such as PIO, timer, RSB, UART, I2C, and IR in the PRCM domain.
- Relies on parent clocks supplied via firmware names like `losc`, `hosc`, `pll-periph`, and `iosc`, which connect this reduced CCU back to the larger SoC clock topology.

## Risks
- The A83T-specific IR implementation changes both parent type and predivider semantics; if the wrong descriptor is matched, the IR clock model will be wrong.
- The reused `sun8i_r_ccu_clks[]` list includes both generic and A83T-specific IR objects, so only the onecell export table prevents the wrong one from being exposed.
- Because PRCM clocks are often used for wakeup-capable or always-on peripherals, mis-modeling here can be subtle and board-specific.

## Test/Build Signals
- Build signals include successful compilation of all three descriptors and correct population of `CLK_NUMBER` from `ccu-sun8i-r.h`.
- Runtime signals include OF match-data lookup, MMIO mapping, and successful `devm_sunxi_ccu_probe()`.
- Functional validation should confirm that PRCM-domain consumers resolve the correct IR parent topology on A83T versus H3/A64.

