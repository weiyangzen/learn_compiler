# Research: sources/linux/drivers/clk/meson/c3-peripherals.c

## Purpose
Defines the Amlogic C3 peripheral clock controller exposed as `amlogic,c3-peripherals-clkc`. The file is primarily a SoC clock-topology description: it instantiates RTC-derived clocks, large banks of system and AXI gates, and many peripheral composite clocks for PWM, SPI, SD/eMMC, Ethernet, video, ISP, NNA, and display-related blocks, then hands the aggregate clock table to the common MMIO Meson clock probe.

## Important APIs/Data Structures
- `struct clk_regmap`: wrapper used for every gate, mux, divider, and composite element backed by register offsets in this controller.
- `struct meson_clk_dualdiv_data` plus `c3_rtc_32k_div_table`: models the low-power RTC 32 KHz synthesis path from `oscin`.
- `struct clk_parent_data`: names external parents such as `oscin`, `sysclk`, `axiclk`, `fdiv*`, `gp*`, and `hifi`.
- `MESON_PCLK`, `MESON_PCLK_RO`, `MESON_COMP_SEL`, `MESON_COMP_DIV`, `MESON_COMP_GATE`: macros from shared Meson helpers that stamp out repeated gate and composite definitions.
- `c3_peripherals_hw_clks[]`: the exported `clk_hw` index table keyed by `dt-bindings/clock/amlogic,c3-peripherals-clkc.h`.
- `meson_clkc_mmio_probe` and `struct meson_clkc_data`: integration hooks that register the full clock bank with the common Meson clock controller framework.

## Control Flow
There is almost no imperative runtime logic in this file. The effective flow is declarative:
1. Register offsets are defined for each hardware control register.
2. Primitive and composite clocks are instantiated in dependency order, starting with RTC and bus gates, then generic clocks and block-specific composites.
3. Clock pointers are collected into `c3_peripherals_hw_clks[]`.
4. Platform-driver probe dispatches to `meson_clkc_mmio_probe`, which maps registers and registers the clocks described here.
5. At runtime, the common clock framework invokes the shared regmap, divider, mux, or dual-divider ops referenced by each `clk_init_data`.

## Dependencies
- Linux common clock framework types and helpers from `<linux/clk-provider.h>`.
- Meson shared clock primitives from `clk-regmap.h`, `clk-dualdiv.h`, and `meson-clkc-utils.h`.
- Register-backed helper ops implemented in sibling files such as `clk-regmap.c` and `clk-dualdiv.c`.
- Clock ID contract from `dt-bindings/clock/amlogic,c3-peripherals-clkc.h`.
- External parent clocks provided by other clock controllers or firmware, including `sysclk`, `axiclk`, `oscin`, PLL-derived `fdiv*` clocks, and `gp*` clocks.

## Integration Points
- Device tree compatible: `amlogic,c3-peripherals-clkc`.
- Consumed by peripheral drivers through CCF clock lookups using the `CLKID_*` indices exported here.
- Relies on the C3 PLL controller for parents like `gp0`, `gp1`, `hifi`, and fixed-divider outputs.
- Exposes critical bus and controller clocks whose enable state affects IRQ delivery, CPU configuration, NIC access, DDR access, and storage/IO timing.

## Risks
- Several comments document clocks that Linux should not freely manage, including `sys_mmc_pclk` for DDR PHY state initialized in boot stages.
- Multiple gates are flagged `CLK_IS_CRITICAL`; incorrect edits could stall interrupt routing, CPU control updates, NIC connectivity, or DDR access.
- The file contains hardware quirks, such as the `fclk_25m_div` comment noting value `0` behaves like divide-by-2, which means generic divider assumptions can be wrong.
- Parent tables encode sparse hardware mux values; changing parent order without updating value tables would silently misroute clocks.
- This file is large and table-driven, so index drift between `CLKID_*` constants and `c3_peripherals_hw_clks[]` is an easy regression class.

## Test/Build Signals
- Build signals: compile coverage comes from this translation unit plus the referenced Meson helper objects and dt-binding constants.
- Registration failures would appear when probing `c3-peripherals-clkc` because the platform driver delegates directly to `meson_clkc_mmio_probe`.
- Functional validation comes from subsystem drivers that consume these clocks: RTC/CEC-style low-rate paths, SPI, SD/eMMC, Ethernet, ISP, video decode, display, NNA, and PWM drivers.
- Runtime regressions are likely to surface as boot instability, missing peripheral clocks, or device-tree clock lookup failures rather than unit-test failures.
