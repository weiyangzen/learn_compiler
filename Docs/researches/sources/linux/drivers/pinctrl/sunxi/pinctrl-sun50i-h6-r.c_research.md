# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun50i-h6-r.c

## Purpose
This file describes the R_PIO pin controller for the Allwinner H6. It covers PL and PM always-on pins used by low-power serial, debug, wake, and one-wire style functions.

## Important APIs/Data Structures
`sun50i_h6_r_pins` covers PL0-PL10 and PM0-PM4, with a documented hole between PL and PM banks. PL functions include `s_rsb`, `s_i2c`, `s_uart`, `s_jtag`, `s_pwm`, `s_cir_rx`, and `s_w1`; PM2 also exposes `1wire`. Pins include banked EINT definitions. `sun50i_h6_r_pinctrl_data` sets `.pin_base = PL_BASE`, `.irq_banks = 2`, and `.io_bias_cfg_variant = BIAS_VOLTAGE_PIO_POW_MODE_SEL`.

## Control Flow
`sun50i_h6_r_pinctrl_probe()` calls `sunxi_pinctrl_init()` with the descriptor. The OF table matches `allwinner,sun50i-h6-r-pinctrl`, and `builtin_platform_driver()` registers the driver.

## Dependencies
The source depends on `pinctrl-sunxi.h` and Linux init, OF, platform-device, and pinctrl headers. The common Sunxi core handles the PL base offset, bank hole, GPIO registration, IRQ setup, and bias configuration.

## Integration Points
The driver binds to H6 R_PIO nodes and provides pinctrl states for RSB/I2C, secure UART/JTAG, PWM, CIR receive, one-wire, wake GPIOs, and PL/PM external interrupts. It complements the main H6 PIO driver rather than replacing it.

## Risks
The PL-to-PM hole and non-zero pin base require correct common-core bank math. The file uses the PIO power mode select bias variant, so copy-paste to related SoCs with different bias registers would be unsafe. Shared functions such as `s_rsb` versus `s_i2c` on the same pins require precise device-tree function names.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_SUN50I_H6_R` compiling `pinctrl-sun50i-h6-r.o`. Runtime signals include successful binding to the H6 R-PIO compatible, visible PL/PM pins with the expected gap, functional PL/PM EINTs, and working low-power serial/debug muxes.
