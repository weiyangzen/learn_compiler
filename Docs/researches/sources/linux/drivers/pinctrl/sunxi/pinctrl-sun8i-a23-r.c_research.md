# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun8i-a23-r.c

## Purpose

This file registers the reduced low-power pin controller for the Allwinner Sun8i A23. It covers the PL bank used for special/secure peripherals and wake-capable GPIO style functions.

## Important APIs/Data Structures

`sun8i_a23_r_pins` contains 12 PL pin descriptors. The table provides GPIO input/output, secure UART, secure JTAG, secure I2C/TWI, RSB, secure PWM, and PL interrupt functions where supported. IRQ functions use `SUNXI_FUNCTION_IRQ_BANK()` with mux value 0x6 and bank 0.

`sun8i_a23_r_pinctrl_data` sets the pins table, `npins`, `pin_base = PL_BASE`, one IRQ bank, and `disable_strict_mode = true`.

## Control Flow

The platform driver matches `allwinner,sun8i-a23-r-pinctrl`. Probe calls `sunxi_pinctrl_init()` with the static descriptor. There is no variant flag or DT-driven pin table construction.

## Dependencies

The file depends on `pinctrl-sunxi.h` for PL base numbering, descriptor macros, and the shared initializer. Linux platform-device, OF, init, and pinctrl headers provide driver registration and match support.

## Integration Points

This driver is the pinctrl provider for A23 PL-bank device-tree consumers. It integrates secure low-power peripherals such as `s_uart`, `s_jtag`, `s_i2c`, `s_twi`, `s_rsb`, and `s_pwm`, plus interrupt-capable PL pins.

## Risks

Because all pins are in an offset PL bank, `pin_base` must stay aligned with the common Sunxi numbering scheme. Misstated mux values would silently route secure peripherals or IRQ lines to the wrong function. Disabled strict mode may allow overlapping GPIO/peripheral use that relies on board-level discipline.

## Test/Build Signals

There are no local tests. Useful signals are clean compilation with the common Sunxi pinctrl code, successful OF binding to `allwinner,sun8i-a23-r-pinctrl`, and boot-time pinctrl requests for PL pins resolving without unknown-function failures. IRQ testing should cover PL_EINT-capable lines.
