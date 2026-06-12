# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun8i-a83t-r.c

## Purpose

This file registers the reduced PL-bank pin controller for the Allwinner Sun8i A83T. It handles special low-power pins separate from the main A83T controller.

## Important APIs/Data Structures

`sun8i_a83t_r_pins` defines 13 PL pins with GPIO, secure UART, secure JTAG, secure I2C, RSB, secure PWM, secure CIR receive, and IRQ options. `sun8i_a83t_r_pinctrl_data` sets the pins table, `npins`, `pin_base = PL_BASE`, and one IRQ bank.

Unlike some neighboring R-controller files, this descriptor does not set `disable_strict_mode`, so it relies on the common core's default strictness.

## Control Flow

The OF match table binds `allwinner,sun8i-a83t-r-pinctrl`. Probe calls `sunxi_pinctrl_init()` with the descriptor, and the common Sunxi pinctrl core performs the actual registration.

## Dependencies

The driver depends on `pinctrl-sunxi.h` for PL numbering and descriptor macros, and on Linux OF/platform-driver infrastructure for device matching and probe dispatch.

## Integration Points

This controller serves PL pin requests from device tree, especially always-on or secure peripherals (`s_uart`, `s_jtag`, `s_i2c`, `s_rsb`, `s_pwm`, `s_cir_rx`) and low-power interrupt lines. Its global pin numbers must not collide with the main A83T pinctrl provider.

## Risks

The key risks are incorrect PL base numbering and IRQ mux/bank annotations. Since strict mode is not disabled here, DT configurations that rely on overlapping GPIO and peripheral ownership may fail earlier than in drivers that explicitly disable strict mode. That can be intentional, but it is an integration difference worth preserving.

## Test/Build Signals

There are no file-local tests. Build signals are successful compilation and linkage with the Sunxi core. Runtime signals are successful binding to `allwinner,sun8i-a83t-r-pinctrl`, functional PL GPIOs, working secure peripheral muxes, and IRQ delivery for advertised PL interrupt pins.
