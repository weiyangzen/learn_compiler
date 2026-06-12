# Research: sources/linux/drivers/clk/mediatek/clk-mt6795-pericfg.c

## Purpose
This file implements the MT6795 peripheral clock provider. It combines UART source-selection muxes, a larger peripheral gate bank, and a simple reset-controller mapping for peripheral devices.

## Important APIs and data structures
- `struct mtk_gate_regs peri_cg_regs` describes the peripheral gate registers.
- `DEFINE_SPINLOCK(mt6795_peri_clk_lock)` is the local lock used by composite clock helpers.
- `struct mtk_composite peri_clks[]` defines UART parent-selection muxes.
- `struct mtk_gate peri_gates[]` contains gates for NFI, PWM, USB, AP DMA, MSDC, UART, I2C, AUXADC, and SPI.
- `u16 peri_rst_ofs[]`, `u16 peri_idx_map[]`, and `struct mtk_clk_rst_desc clk_rst_desc` model the peripheral reset bank.
- `clk_mt6795_pericfg_probe()` and `clk_mt6795_pericfg_remove()` handle explicit setup and teardown.

## Control flow
Probe maps registers, allocates a onecell provider, registers the reset controller, then registers the gate set and the UART composite muxes, and finally publishes the provider. If composite registration or provider publication fails, it explicitly unregisters the earlier pieces. Remove performs the reverse sequence and frees the onecell container.

## Dependencies
This file depends on `clk-gate.h`, `clk-mtk.h`, `reset.h`, Linux platform-device APIs, and the MT6795 clock/reset binding headers. It also depends on parent clocks such as `axi_sel`, `usb30_sel`, `msdc50_0_sel`, `irda_sel`, and `spi_sel` being exported by other MT6795 clock providers.

## Integration points
Peripheral drivers are the direct consumers of this provider, especially UART, I2C, SPI, PWM, USB, and storage blocks. The local reset-controller descriptor exposes reset lines to Linux reset consumers. The UART muxes bridge top-level `uart_sel` into per-instance selectors, so the file integrates both with root clocking and with leaf peripheral devices.

## Risks
The combination of muxes, gates, and resets increases coupling and makes partial-probe failure handling more important than in simpler leaf drivers. Parent names for storage and USB paths are especially sensitive because those devices are often used early in bring-up. Incorrect reset index mapping would not show up at clock-provider registration time but would break reset consumers later.

## Test and build signals
Signals include successful build against both clock and reset bindings, successful probe of the reset controller, and resolution of UART mux clocks and peripheral gates by downstream device drivers. Storage, USB, and UART function are practical runtime checks for this provider.
