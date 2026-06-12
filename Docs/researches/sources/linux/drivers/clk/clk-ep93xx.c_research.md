# Research: sources/linux/drivers/clk/clk-ep93xx.c

## Purpose
Implements EP93xx clock control on top of the EP93xx syscon auxiliary regmap device, reconstructing PLL-derived fixed clocks and registering configurable gate, mux, and divider clocks for UART, DMA, video, ADC, keypad, USB, and I2S domains.

## Important APIs/data structures
- `struct ep93xx_clk_priv` owns the regmap/MMIO handle, lock, fixed clocks, and variable `struct ep93xx_clk` array.
- `calc_pll_rate()` and `ep93xx_plls_init()` decode the bootloader-programmed PLL configuration into fixed-rate CCF clocks.
- `clk_ep93xx_gate_ops`, `clk_ddiv_ops`, and `ep93xx_div_ops` implement simple gates, muxed digital dividers, and small enumerated divider clocks.
- Helper initializers include `ep93xx_uart_clock_init()`, `ep93xx_dma_clock_init()`, and `ep93xx_register_div()`.

## Control flow
- `ep93xx_clk_probe()` allocates private state, initializes PLL-derived fixed clocks, then builds secondary clocks in layers: USB/UART/DMA fixed and gated clocks, keypad/ADC dividers, video and I2S digital dividers, then I2S SCLK/LRCLK children.
- Rate selection for video/I2S master clocks searches parent choices and legal predivider/divider pairs to approximate the requested rate.
- Many updates use `ep93xx_clk_write()` under the auxiliary lock because the syscon block is shared.
- `of_clk_ep93xx_get()` maps DT clock IDs either to fixed entries or to the registered variable `reg[]` clocks.

## Dependencies
- Auxiliary bus integration via `struct ep93xx_regmap_adev`.
- Regmap plus direct base address access for gate helpers.
- DT binding IDs from `dt-bindings/clock/cirrus,ep9301-syscon.h`.

## Integration points
- Binds as auxiliary driver `soc_ep93xx.clk-ep93xx` and variant `soc_ep93xx.clk-ep93xx.e2`.
- Publishes an OF clock provider used by EP93xx peripheral drivers.
- Relies on the shared syscon provider to serialize register writes safely.

## Risks
- Probe reuses a single `ret` variable across many registration calls and does not consistently abort after each one, so intermediate failures can be overwritten.
- The driver assumes bootloader PLL programming is authoritative and only reconstructs those rates; it does not attempt full runtime PLL reprogramming.
- Mixed use of regmap reads and raw MMIO-backed gate helpers means incorrect locking or external register writers could create hard-to-trace races.

## Test/build signals
- No dedicated tests live here.
- Build/runtime signals include auxiliary device matching, successful fixed-clock reconstruction, and final `devm_of_clk_add_hw_provider()` registration.
