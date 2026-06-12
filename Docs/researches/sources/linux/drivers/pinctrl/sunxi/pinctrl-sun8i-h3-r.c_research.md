# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun8i-h3-r.c

## Purpose

This file registers the reduced PL-bank pin controller for the Allwinner Sun8i H3. It covers low-power/special pins separate from the main H3 controller.

## Important APIs/Data Structures

`sun8i_h3_r_pins` defines 12 PL pins with GPIO, secure I2C, secure UART, secure JTAG, secure PWM, secure CIR receive, and interrupt functions. `sun8i_h3_r_pinctrl_data` sets the pin table, `npins`, one IRQ bank, `pin_base = PL_BASE`, `irq_read_needs_mux = true`, and `disable_strict_mode = true`.

## Control Flow

OF matching on `allwinner,sun8i-h3-r-pinctrl` invokes `sun8i_h3_r_pinctrl_probe()`. Probe delegates to `sunxi_pinctrl_init()`, which registers the controller and interrupt support from the descriptor.

## Dependencies

The file depends on `pinctrl-sunxi.h` for PL base numbering, descriptor macros, and the shared initializer. Linux OF/platform-device and pinctrl headers provide the driver-binding layer.

## Integration Points

The controller supplies H3 PL pins to DT consumers for always-on serial, I2C, JTAG, PWM, CIR receive, GPIO, and wake/interrupt use. `irq_read_needs_mux` tells the shared IRQ code that reading interrupt state requires attention to the pin mux state, which is part of the hardware integration contract.

## Risks

The R-controller's global pin base and IRQ mux handling are easy to break if copied from a main-controller file. Incorrect `irq_read_needs_mux` handling could affect interrupt reads. Disabled strict mode permits overlapping uses that must be correct in DT and board design.

## Test/Build Signals

There are no file-local tests. Build signals are successful compilation with the Sunxi core. Runtime signals are binding to `allwinner,sun8i-h3-r-pinctrl`, working PL GPIO/peripheral muxes, and correct interrupt behavior on PL EINT-capable pins.
