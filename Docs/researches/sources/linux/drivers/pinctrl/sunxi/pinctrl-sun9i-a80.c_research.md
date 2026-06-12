# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun9i-a80.c

## Purpose

This file describes the main pin controller for the Allwinner Sun9i A80. It statically declares 132 pins across PA through PH and registers the main A80 pinctrl platform driver.

## Important APIs/Data Structures

`sun9i_a80_pins` is the SoC pin/function table. Function strings include GPIO, GMAC, HDMI, CSI/MCSI, LCD0, LVDS0/LVDS1, MMC, NAND and `nand0_b`, I2C0-4, SPI0-3, UART0-5, TS, clock outputs, eclk, and PWM. `sun9i_a80_pinctrl_data` provides the table, pin count, five IRQ banks, `disable_strict_mode = true`, and `io_bias_cfg_variant = BIAS_VOLTAGE_GRP_CONFIG`.

## Control Flow

OF matching on `allwinner,sun9i-a80-pinctrl` calls `sun9i_a80_pinctrl_probe()`. Probe calls `sunxi_pinctrl_init()`, and the shared Sunxi core registers mux, GPIO, IRQ, and pin configuration support using the descriptor.

## Dependencies

The file depends on Linux OF/platform-device support, pinctrl core declarations, and `pinctrl-sunxi.h` for macros, descriptor fields, and bias variant constants. It assumes the common core handles five IRQ banks and group voltage-bias configuration.

## Integration Points

This is the DT pinctrl provider for A80 main-bank peripherals. The separate A80 R-controller handles PL-PN special banks. The IO-bias variant ties this static mux table into pin configuration paths for voltage group configuration.

## Risks

The large table has many high-fanout peripherals, so mux mistakes can break core board features such as storage, display, networking, or camera. Five IRQ banks increase the chance of bank/line errors. The bias variant is hardware-sensitive and can affect electrical reliability. Disabled strict mode may allow conflicting users.

## Test/Build Signals

There are no in-file tests. Build signals are successful compilation and linkage with Sunxi pinctrl core support for bias variants. Runtime signals include successful binding for `allwinner,sun9i-a80-pinctrl`, correct DT pinctrl state resolution, interrupt delivery across declared banks, and working bias configuration where requested.
