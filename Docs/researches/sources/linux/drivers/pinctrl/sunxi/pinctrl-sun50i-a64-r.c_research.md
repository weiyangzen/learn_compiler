# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun50i-a64-r.c

## Purpose
This file describes the R-PIO special pin controller for the Allwinner A64. It exposes the PL bank used by low-power/system peripherals and GPIO interrupts.

## Important APIs/Data Structures
`sun50i_a64_r_pins` defines PL0-PL12. Mux functions include GPIO input/output, `s_rsb`, `s_i2c`, `s_uart`, `s_jtag`, `s_pwm`, and `s_cir_rx`; every listed PL pin has a `SUNXI_FUNCTION_IRQ_BANK()` EINT mapping. `sun50i_a64_r_pinctrl_data` supplies the pin table, `.pin_base = PL_BASE`, and `.irq_banks = 1`.

## Control Flow
`sun50i_a64_r_pinctrl_probe()` invokes `sunxi_pinctrl_init()` with the local descriptor. The OF match table binds `allwinner,sun50i-a64-r-pinctrl`, and `builtin_platform_driver()` registers the platform driver during built-in initialization.

## Dependencies
The file depends on standard OF, platform device, and pinctrl headers plus `pinctrl-sunxi.h`. GPIO/pinctrl/IRQ behavior is delegated to the shared Sunxi implementation.

## Integration Points
This driver provides pinctrl services for the A64 R_PIO node in device tree. It is used by low-power serial bus consumers such as RSB/I2C, secure UART/JTAG, PWM, CIR receive, wake GPIOs, and PL-bank external interrupts.

## Risks
The R controller uses `PL_BASE`, so incorrect base handling would collide with or mislabel main PIO pins. Some pins share `s_rsb` and `s_i2c` alternatives with identical signal roles, which makes device-tree function selection important. No explicit IO-bias variant is set here, so changes in common defaults could alter pad configuration behavior.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_SUN50I_A64_R` compiling `pinctrl-sun50i-a64-r.o`. Runtime signals include binding to the A64 R-PIO compatible, PL0-PL12 visibility, working PL EINT lines, and correct muxing of RSB/I2C, UART, JTAG, PWM, and CIR receive pins.
