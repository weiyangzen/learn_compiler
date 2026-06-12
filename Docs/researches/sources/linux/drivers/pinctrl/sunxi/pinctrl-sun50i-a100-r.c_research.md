# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun50i-a100-r.c

## Purpose
This file describes the always-on R-PIO pin controller for the Allwinner A100. It provides the small PL-bank pin table used for low-power or system-control peripherals such as secure I2C, UART, JTAG, PWM, and CIR.

## Important APIs/Data Structures
`a100_r_pins` defines PL0-PL11 with GPIO input/output and alternate functions: `s_i2c0`, `s_i2c1`, `s_uart0`, `s_jtag`, `s_pwm`, and `s_cir`. Each pin has `SUNXI_FUNCTION_IRQ_BANK(0x6, 0, line)` for PL EINT lines. `a100_r_pinctrl_data` sets `.pin_base = PL_BASE`, `.irq_banks = 1`, and `.io_bias_cfg_variant = BIAS_VOLTAGE_PIO_POW_MODE_CTL`.

## Control Flow
`a100_r_pinctrl_probe()` calls `sunxi_pinctrl_init()` with the local descriptor. OF matching uses `allwinner,sun50i-a100-r-pinctrl`, the match table is exported with `MODULE_DEVICE_TABLE()`, and registration uses `module_platform_driver()`.

## Dependencies
The file depends on `pinctrl-sunxi.h` and standard Linux module, OF, pinctrl, and platform-device headers. The shared Sunxi core provides all register access, GPIO, pinmux, pinconf, and IRQ handling.

## Integration Points
It binds to the A100 R-PIO device-tree node and serves consumers needing PL pins. Integration is especially relevant for always-on or system-control blocks that use secure I2C, secure UART, JTAG, PWM, CIR input, and wake-capable GPIO interrupts.

## Risks
R-PIO pin numbering depends on `PL_BASE`; a wrong base would make GPIO numbers and pin names inconsistent with the rest of the SoC. The A100 R controller uses the PIO power mode control bias variant, so applying an older or different bias model could misconfigure pad voltage. Because the driver can be modular, device consumers may defer until it loads.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_SUN50I_A100_R` producing `pinctrl-sun50i-a100-r.o`. Runtime signals include module or built-in driver binding to `sun50i-a100-r-pinctrl`, PL0-PL11 appearing in pinctrl debugfs, working PL EINT interrupts, and correct muxing of `s_i2c*`, `s_uart0`, `s_jtag`, `s_pwm`, and `s_cir`.
