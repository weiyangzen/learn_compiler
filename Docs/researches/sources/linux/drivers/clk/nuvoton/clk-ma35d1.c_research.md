# Research: sources/linux/drivers/clk/nuvoton/clk-ma35d1.c

## Purpose
Main MA35D1 clock-controller driver that registers the SoC's complete clock tree: fixed oscillators, PLLs, derived fixed factors, muxes, dividers, and a very large set of peripheral gates.

## Important APIs/Data Structures
- `DEFINE_SPINLOCK(ma35d1_lock)` serializes shared clock-register updates.
- Dozens of `struct clk_parent_data` arrays describe legal parent sets for CPU, bus, timer, UART, watchdog, SPI, I2S, CAN, display, and output clocks.
- Helper constructors `ma35d1_clk_fixed()`, `ma35d1_clk_mux_parent()`, `ma35d1_clk_mux()`, `ma35d1_clk_divider*()`, `ma35d1_clk_fixed_factor()`, and `ma35d1_clk_gate()` wrap common CCF registration patterns.
- `ma35d1_get_pll_setting()` reads DT properties that describe per-PLL operating mode.
- `ma35d1_clocks_probe()` allocates `clk_hw_onecell_data`, maps the controller registers, registers every clock, and ends with `devm_of_clk_add_hw_provider()`.

## Control Flow
The platform driver is registered at `postcore_initcall()` time. On probe, the driver maps the clock-controller MMIO space, creates the root oscillators, reads DT PLL mode settings, registers each PLL through `ma35d1_reg_clk_pll()`, then builds the rest of the tree in topological order from system clocks down to peripheral mux/divider/gate triplets. The final step exposes the one-cell provider for DT consumers.

## Dependencies
Depends on DT bindings `nuvoton,ma35d1-clk.h`, the helper exports in `clk-ma35d1-pll.c` and `clk-ma35d1-divider.c`, platform-driver infrastructure, and a dense set of generic CCF registration helpers.

## Integration Points
This is the authoritative clock provider for all MA35D1 peripherals, including CA35 core clocks, AXI/HCLK/PCLK branches, display/camera blocks, timers, many UARTs, SPI/QSPI, I2S, watchdogs, ADC/EADC, and GPIO gate clocks. Consumers reference the indices from the DT binding header and receive `clk_hw` handles from the one-cell provider.

## Risks
The file hardcodes a very large topology in one probe function, so index drift between the binding header and registration order is a major maintenance risk. Several parent arrays intentionally include `index = -1` placeholders; if the mux width or parent ordering changes, the invalid slots can expose undefined parent selections to consumers.

## Test/Build Signals
Primary build coverage is `CONFIG_CLK_MA35D1` with `COMPILE_TEST`. Runtime validation needs boot on MA35D1 hardware, successful provider registration, sane summaries for major roots and buses, and spot checks across representative peripherals such as timers, UARTs, SPI, display, and ADC clocks.
