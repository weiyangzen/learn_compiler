# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun50i-a64.c

## Purpose
This file describes the main PIO pin controller for the Allwinner A64. It provides pin and mux metadata for the shared Sunxi pinctrl core to expose A64 GPIO, pinmux, pinconf, and interrupt capabilities.

## Important APIs/Data Structures
`a64_pins` covers PB0-PB9, PC0-PC16, PD0-PD24, PE0-PE17, PF0-PF6, PG0-PG13, and PH0-PH11. Functions include GPIO, UART, I2C, SPI, MMC, NAND, EMAC, LCD, LVDS, CSI/CCIR, TS, audio interfaces, SIM, PWM, SPDIF, JTAG, PLL, and microphone-related muxes. `a64_pinctrl_data` records the pin array, pin count, and `.irq_banks = 3`.

## Control Flow
`a64_pinctrl_probe()` calls `sunxi_pinctrl_init()` with `a64_pinctrl_data`. The platform driver matches `allwinner,sun50i-a64-pinctrl` and is registered with `builtin_platform_driver()`.

## Dependencies
The source depends on `pinctrl-sunxi.h` for all Sunxi pin description macros and registration helpers, plus Linux module, OF, platform, and pinctrl headers. The common Sunxi code interprets the three IRQ banks and individual pin mux definitions.

## Integration Points
The driver binds to the A64 main PIO node and provides pin states to storage, display, camera, networking, audio, and serial-bus consumers. GPIO and EINT support for the configured banks is exposed through the common pinctrl/GPIO path.

## Risks
The descriptor does not provide an explicit IRQ bank map, so it relies on common sequential mapping assumptions for the three IRQ banks. Large banks with many alternate functions increase the risk of invalid mux values or DTS function names. Display, camera, and storage pins often have tight board-level constraints, so table mistakes can be user-visible early in boot.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_SUN50I_A64` compiling `pinctrl-sun50i-a64.o`. Runtime signals include binding to `sun50i-a64-pinctrl`, expected PB-PH pin exposure, successful muxing for MMC/UART/I2C/SPI/EMAC/display functions, and functional GPIO interrupts on the supported banks.
