# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun8i-a23.c

## Purpose

This file is the main Allwinner Sun8i A23 pin controller description. It statically maps 111 pins across banks PA through PH to GPIO, peripheral, and interrupt mux options.

## Important APIs/Data Structures

`sun8i_a23_pins` is the central `struct sunxi_desc_pin` array. It uses the common Sunxi pin macros to declare functions for CSI, LCD0, LVDS0, MMC, NAND, I2C, I2S, JTAG, SPI, UART, PWM, GPIO, and interrupt-capable pins.

`sun8i_a23_pinctrl_data` points to the table, sets `npins`, declares three IRQ banks, and disables strict mode. The match table contains the single compatible `allwinner,sun8i-a23-pinctrl`.

## Control Flow

The platform bus calls `sun8i_a23_pinctrl_probe()` after an OF match. Probe delegates to `sunxi_pinctrl_init()` with the static descriptor, letting the shared Sunxi core register the controller and expose pin groups, mux functions, GPIO ranges, and IRQ handling.

## Dependencies

The file depends on Linux platform/OF infrastructure and `pinctrl-sunxi.h`. The common Sunxi core interprets the descriptor layout, mux values, IRQ-bank annotations, and strict-mode flag.

## Integration Points

Board DT pinctrl states bind to this provider by naming A23 pins and function strings from the table. The controller supports mainstream A23 devices such as display, camera, storage, audio, serial, and bus peripherals. IRQ-capable banks integrate with GPIO interrupt consumers through the common Sunxi irqchip support.

## Risks

The dense function table is hardware contract data. Wrong mux values, missing functions, or incorrect EINT bank/line annotations can break board peripherals without compiler diagnostics. The three-bank IRQ declaration must match the table's IRQ functions. Disabled strict mode can mask resource conflicts.

## Test/Build Signals

There are no in-file tests. Build signals are successful compilation and macro expansion. Runtime signals include binding to `allwinner,sun8i-a23-pinctrl`, DT pinctrl states selecting expected muxes, GPIO banks registering, and GPIO interrupts firing from each advertised IRQ bank.
