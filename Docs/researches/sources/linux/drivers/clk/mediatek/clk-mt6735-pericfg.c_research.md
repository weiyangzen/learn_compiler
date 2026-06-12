# Research: sources/linux/drivers/clk/mediatek/clk-mt6735-pericfg.c

## Purpose
This driver owns the MT6735 pericfg clock and reset domain. It exposes peripheral gates for PWM, USB, IR, DMA, MSDC, UART, BTIF, I2C, AUXADC, and SPI, and it publishes reset mappings for many of those same devices.

## Important APIs/Data Structures
Important structures are `peri_cg_regs`, `pericfg_gates[]`, `pericfg_rst_bank_ofs`, `pericfg_rst_idx_map`, `pericfg_resets`, and `pericfg_clks`. The table ties each peripheral clock to top-level parents such as `disppwm_sel`, `usb20_sel`, `irda_sel`, `spi_sel`, and several MSDC muxes.

## Control Flow
The `mediatek,mt6735-pericfg` OF match selects `pericfg_clks`, and `mtk_clk_simple_probe()` registers both the gate set and the reset mapping. The reset side uses two banks and an explicit index map to translate binding constants into bit positions.

## Dependencies
It depends on the shared gate/reset infrastructure, MT6735 peripheral dt-bindings, and the MT6735 topckgen driver for all named parent clocks.

## Integration Points
This is a key provider for basic peripherals. Many serial, storage, IR, and USB-related drivers will source clocks and resets from this node, so it is a central integration point even though the file itself is table-driven.

## Risks
The reset index map is broad enough that wrong entries can produce difficult-to-trace device behavior. Because multiple peripherals share similar parent names and adjacent bit positions, copy-paste errors are a realistic maintenance risk.

## Test/Build Signals
Good signals are successful registration of the peripheral gate domain and reset controller, plus healthy probing of UART, I2C, SPI, USB, and MSDC consumers. Reset misuse or missing parent clocks will usually show up immediately in those clients.
