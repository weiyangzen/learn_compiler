# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun50i-a100.c

## Purpose
This file describes the main PIO pin controller for the Allwinner A100. It provides a broad pin/function table for banks PB through PH and registers it through the shared Sunxi pinctrl core.

## Important APIs/Data Structures
`a100_pins` covers PB0-PB10, PC0-PC16, PD0-PD23, PE0-PE9, PF0-PF6, PG0-PG13, and PH0-PH19. Function names include MMC, NAND, UART, SPI, I2C, I2S, DMIC, SPDIF, EMAC, CSI, DSI, LCD, LVDS, TCON, LEDC, PWM, JTAG, PLL, CIR, and GPIO. `a100_irq_bank_map` maps IRQ banks to physical banks `{ 1, 2, 3, 4, 5, 6, 7 }`. `a100_pinctrl_data` sets the pin table, seven IRQ banks, the IRQ map, and `BIAS_VOLTAGE_PIO_POW_MODE_CTL`.

## Control Flow
The platform probe is minimal: `a100_pinctrl_probe()` calls `sunxi_pinctrl_init()`. The driver matches `allwinner,sun50i-a100-pinctrl`, exports the OF match table with `MODULE_DEVICE_TABLE()`, and registers via `module_platform_driver()`.

## Dependencies
The source depends on `pinctrl-sunxi.h` for all Sunxi descriptors and init helpers, and on Linux module, OF, pinctrl, and platform-device headers. Runtime behavior depends on the shared Sunxi core handling the descriptor's IRQ map and bias variant.

## Integration Points
It is the device-tree pinctrl provider for A100 main PIO. Consumers reference the function names in pinctrl states for storage, networking, display, camera, audio, serial buses, and GPIO interrupts. The IRQ bank map connects PB-PH EINT definitions to the interrupt-controller side of the common driver.

## Risks
The table has many multimedia and serial mux alternatives, so any function value or comment mismatch can affect board pin states. IRQ mapping begins at PB and spans seven banks; an incorrect count or map entry can break GPIO interrupts on a whole bank. Module registration means boot-critical consumers must ensure the driver is available early enough in the configured kernel.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_SUN50I_A100` compiling `pinctrl-sun50i-a100.o`. Runtime signals include successful binding to `sun50i-a100-pinctrl`, visible PB-PH pin groups, working GPIO IRQs across mapped banks, and successful muxing for common A100 peripherals such as MMC, UART, SPI, I2C, display, audio, and EMAC.
