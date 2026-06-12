# Research: sources/linux/drivers/clk/aspeed/clk-ast2600.c

## Purpose
Implements clock and reset support for the Aspeed AST2600 (G6) BMC family, including early core-clock registration, a platform driver for gate/derived clocks, and revision-specific PLL/ratio handling.

## Important APIs/Data Structures
- Global state: `aspeed_g6_clk_lock`, `aspeed_g6_clk_data`, `scu_g6_base`, `soc_rev`.
- Static gate table `aspeed_g6_gates[]` spanning clock and reset bits across two register banks.
- Divider tables for eMMC, MAC, ECLK, and general divisors.
- PLL decoders: `ast2600_calc_pll()`, `ast2600_calc_apll()`.
- Gate/reset helpers: `get_bit()`, `get_reset_reg()`, `get_clock_reg()`, `aspeed_g6_clk_*`, `aspeed_g6_reset_*`, `aspeed_g6_clk_hw_register_gate()`.
- Init/probe paths: `aspeed_g6_cc_init()`, `aspeed_g6_cc()`, `aspeed_g6_clk_probe()`.

## Control Flow
`aspeed_g6_cc_init()` maps the SCU, reads the silicon revision, allocates a deferred onecell table, and registers core clocks early through `aspeed_g6_cc()`. That early path creates `clkin`, decodes HPLL/MPLL/DPLL/EPLL/APLL, computes AHB/APB ratios from straps with revision-specific divisor tables, and sets up fixed clocks such as USB PHY, I3C, and FSI. Later, `aspeed_g6_clk_probe()` registers a reset controller, derives UART/UARTX fixed rates from SCU bits, builds eMMC/SDIO/MAC/LHCLK/BCLK/VCLK/ECLK clocks, tweaks some SCU selection registers, and finally registers all gate clocks from `aspeed_g6_gates[]`, using custom set/clear register semantics and implicit reset sequencing.

## Dependencies
- Syscon/regmap and MMIO access to AST2600 SCU registers.
- Common clock framework registration helpers for fixed, fixed-factor, divider, mux, and gate clocks.
- Reset-controller framework.
- DT binding IDs from `dt-bindings/clock/ast2600-clock.h`.

## Integration Points
- Publishes the AST2600 SCU as an OF clock provider and reset provider.
- Handles the AST2600 split set/clear register scheme, unlike the older AST2400/2500 driver.
- Couples some clock configuration with explicit SCU writes, such as I3C source selection and display-related divider defaults.

## Risks
- The driver uses global singleton state, so it assumes a single relevant SCU instance.
- Several probe-time register writes are policy decisions (`regmap_write(map, 0x308, 0x12000)`, I3C selection updates) that may surprise firmware if ownership boundaries are unclear.
- Clock-gate and reset operations use direct `regmap_write()` to set/clear registers rather than read/modify/write, so they depend on the hardware’s write-one semantics remaining stable.

## Test/Build Signals
- Build signal is successful compilation with AST2600 bindings and shared Aspeed helper types.
- Runtime signals include early clock-provider registration via `CLK_OF_DECLARE_DRIVER`, successful later platform probe, and working reset-controlled gate enables for many AST2600 peripherals.
