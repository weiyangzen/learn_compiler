# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun50i-h616.c

## Purpose
This file describes the main PIO pin controller for the Allwinner H616. It supplies the pin, mux, interrupt-bank, and bias metadata used by the common Sunxi pinctrl implementation.

## Important APIs/Data Structures
`h616_pins` covers PA0-PA12, PC0-PC16, PD0-PD28, PE0-PE22, PF0-PF6, PG0-PG19, PH0-PH10, and PI0-PI16. Functions include GPIO, MMC, NAND, SPI, UART, I2C, I2S, DMIC, SPDIF, HDMI, LCD, LVDS, TCON, CSI, TS, SIM, PWM, IR receive, clock, JTAG, and dual EMAC functions. `h616_irq_bank_map` maps IRQ banks to physical banks `{ 0, 2, 3, 4, 5, 6, 7, 8 }`. `h616_pinctrl_data` sets the pin table, IRQ map, `irq_read_needs_mux = true`, and `BIAS_VOLTAGE_PIO_POW_MODE_CTL`.

## Control Flow
`h616_pinctrl_probe()` calls `sunxi_pinctrl_init()` with the H616 descriptor. The platform driver matches `allwinner,sun50i-h616-pinctrl` and registers through `builtin_platform_driver()`.

## Dependencies
The file depends on Linux module, OF, platform-device, and pinctrl headers plus `pinctrl-sunxi.h`. The shared Sunxi code interprets the descriptor, creates pinctrl/GPIO interfaces, programs bias registers, and configures GPIO interrupt support.

## Integration Points
It is the device-tree provider for H616 main PIO. Consumer nodes use function names from the table for storage, networking, display, camera, audio, serial buses, PWM, and GPIO IRQ states. The IRQ map spans PA and PC-PI while skipping absent or non-interrupt banks as encoded.

## Risks
The IRQ map is broad and non-trivial, so bank index errors could disable interrupts on several banks. H616 uses the PIO power mode control bias variant; using the select variant would target different bias registers. Dense multimedia and networking muxes create high regression risk for board DTS pin states if pin names or function values are changed.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_SUN50I_H616` compiling `pinctrl-sun50i-h616.o`. Runtime signals include successful binding to `sun50i-h616-pinctrl`, visible PA/PC-PI pins, working GPIO interrupts across all mapped banks, and successful muxing for MMC, UART, SPI, I2C, EMAC, display, camera, and audio functions.
