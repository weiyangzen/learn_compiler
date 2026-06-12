# Research: sources/linux/drivers/clk/axis/clk-artpec6.c

## Purpose
This driver initializes the ARTPEC-6 clock controller. It splits the work between an early OF setup path for always-needed core clocks and a later platform-driver probe for peripheral and optional I2S-related clocks.

## Important APIs/data structures
- `struct artpec6_clkctrl_drvdata`: owns the onecell clock table, the mapped syscon base, and the I2S mux spinlock.
- Global `clkdata`: shared state bridging the early `CLK_OF_DECLARE_DRIVER()` setup and the later platform driver probe.
- `i2s_clk_names[]` and `i2s_clk_indexes[]`: map optional I2S clocks into the exported clock table.
- `of_artpec6_clkctrl_setup()`: early registration of base clocks and provider publication.
- `artpec6_clkctrl_probe()`: later registration of peripheral and optional I2S clocks.

## Control flow
The early setup function looks up the mandatory `sys_refclk`, allocates the global driver data, maps the clock controller registers, reads PLL mode strap bits, and derives fixed-factor CPU and bus clocks plus a few always-needed fixed-rate clocks. It initializes the onecell provider and publishes it immediately through `of_clk_add_provider()`. The later probe resolves optional `i2s_refclk` and fractional-clock parents, initializes the mux lock, registers more fixed clocks for NAND, Ethernet, DMA, PTP, SD, I2C, timers, and the fractional divider input, and then creates each I2S clock either as a real mux or as a locked fixed-factor alias depending on which optional parents exist.

## Dependencies
- Common clock framework fixed-rate, fixed-factor, and mux registration helpers.
- DT parent lookup and `of_iomap()` resource mapping.
- ARTPEC6 clock indices from `dt-bindings/clock/axis,artpec6-clkctrl.h`.
- Platform-driver infrastructure for the late probe path.

## Integration points
- Provides clocks to ARTPEC-6 consumers through a onecell DT provider.
- Mixes `CLK_OF_DECLARE_DRIVER()` and a built-in platform driver because some clocks are required before ordinary probing completes.
- Reflects hardware bootstrap PLL settings into the clock tree instead of programming the PLL directly.

## Risks
- The global `clkdata` object assumes a single controller instance and couples early setup to late probe ordering.
- The early path uses `BUG_ON()` for failed register mapping, which turns mapping failure into a hard crash.
- Optional I2S parent combinations change whether the exported clock is mutable or effectively hard-wired, which can surprise consumers expecting a mux.

## Test/build signals
- Build signal: successful registration requires both the early provider path and the platform driver to compile against the same shared state.
- Boot signal: UART, SPI, and core clocks should be available before peripheral probing, validating the early setup path.
- Functional signal: boards with optional I2S references should expose either working muxes or correctly locked fixed-parent I2S clocks based on the DT wiring.
