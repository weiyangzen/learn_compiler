# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun6i-a31-r.c

## Purpose

This file registers the reduced "R" or special pin controller for the Allwinner Sun6i A31. It covers the low-power/special PL and PM banks rather than the main PA-PH controller.

## Important APIs/Data Structures

`sun6i_a31_r_pins` defines 17 pins across PL and PM. PL exposes secure I2C, P2WI, UART, IR, JTAG, GPIO, and interrupt functions. PM exposes GPIO, PM EINT lines, a 1-wire function on PM2, and an RTC clock output on PM7.

`sun6i_a31_r_pinctrl_data` provides the static table to the common core, sets `pin_base = PL_BASE`, declares two IRQ banks, and disables strict mode. IRQ functions use `SUNXI_FUNCTION_IRQ_BANK(0x2, bank, line)`, reflecting that the interrupt mux value is 2 and the interrupt bank is explicit.

## Control Flow

The OF match table binds `allwinner,sun6i-a31-r-pinctrl`. `sun6i_a31_r_pinctrl_probe()` calls `sunxi_pinctrl_init()` directly with the descriptor. There is no variant selection or dynamic DT table generation in this file.

## Dependencies

The file depends on `pinctrl-sunxi.h` for `PL_BASE`, pin/function macros, and `sunxi_pinctrl_init()`. It also uses Linux OF/platform-driver and pinctrl core headers.

## Integration Points

This controller integrates low-power and always-on peripherals into the pinctrl subsystem. It is separate from the main A31 controller, so DT nodes must bind the correct controller when requesting PL or PM pins. The explicit `pin_base` ensures the common core assigns global pin numbers beginning at PL.

## Risks

The main risk is mixing up special-controller pin numbering with main-controller numbering. If `pin_base`, IRQ bank count, or IRQ bank assignments are wrong, PL/PM GPIO interrupts will be routed incorrectly. Because strict mode is disabled, conflicts between GPIO and peripheral users are less likely to be rejected early.

## Test/Build Signals

There are no local tests. Build signals are successful compilation with the shared Sunxi pinctrl core. Runtime signals are successful binding of `allwinner,sun6i-a31-r-pinctrl`, usable PL/PM GPIOs, working low-power serial/I2C-style functions, and correct interrupt delivery for PL_EINT and PM_EINT lines.
