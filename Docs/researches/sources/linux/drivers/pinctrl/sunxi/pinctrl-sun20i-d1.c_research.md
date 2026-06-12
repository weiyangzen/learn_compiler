# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun20i-d1.c

## Purpose
This file describes the main PIO pin controller for the Allwinner Sun20i D1. It provides the pin/function table and the platform-driver glue needed for the shared Sunxi pinctrl core to register D1 pins, GPIOs, pinmux options, pin configuration, and external interrupts.

## Important APIs/Data Structures
The central table is `d1_pins`, a `struct sunxi_desc_pin` array covering banks PB0-PB12, PC0-PC7, PD0-PD22, PE0-PE17, PF0-PF6, and PG0-PG18. Each `SUNXI_PIN()` entry contains `SUNXI_FUNCTION()` mux alternatives and many `SUNXI_FUNCTION_IRQ_BANK()` EINT mappings. `d1_irq_bank_map` maps interrupt banks to physical banks `{ 1, 2, 3, 4, 5, 6 }`. `d1_pinctrl_data` records the pin table, pin count, IRQ bank map, and `BIAS_VOLTAGE_PIO_POW_MODE_CTL` bias variant.

## Control Flow
`d1_pinctrl_probe()` passes `d1_pinctrl_data` to `sunxi_pinctrl_init_with_flags()` with `SUNXI_PINCTRL_NEW_REG_LAYOUT`. The `d1_pinctrl_match` table binds the driver to `allwinner,sun20i-d1-pinctrl`, and `builtin_platform_driver()` registers it during built-in driver initialization.

## Dependencies
The source depends on the Sunxi common pinctrl header `pinctrl-sunxi.h` for descriptor types, pin/function macros, bias variants, and init helpers. It also depends on Linux platform device, OF matching, module, and pinctrl headers.

## Integration Points
Device-tree pinctrl nodes with compatible `allwinner,sun20i-d1-pinctrl` bind here. Consumer nodes use function names from this file, including MMC, UART, SPI, I2C, I2S, LCD, LVDS, DSI, CAN, EMAC, PWM, LEDC, JTAG, IR, SPDIF, and GPIO modes. The IRQ bank map integrates GPIO interrupt handling for banks B through G.

## Risks
D1 uses the new register layout and a specific bias-control variant; using the wrong init flag or bias mode would corrupt register interpretation. Pin tables are large and mux alternatives are dense, so mistakes can break unrelated peripherals sharing the same bank. IRQ bank mapping excludes bank A and starts at PB; a mismatched map would route EINT lines incorrectly.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_SUN20I_D1` compiling `pinctrl-sun20i-d1.o`. Runtime signals include binding to the D1 PIO node, visible PB-PG pins in pinctrl debugfs, working GPIO interrupts on mapped banks, and successful muxing of common boot peripherals such as MMC, UART, SPI, and I2C.
