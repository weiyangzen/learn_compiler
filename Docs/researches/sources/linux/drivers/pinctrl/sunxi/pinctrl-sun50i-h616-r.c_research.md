# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun50i-h616-r.c

## Purpose
This file describes the minimal R_PIO controller for the Allwinner H616. It exposes the two PL pins used for secure RSB or secure I2C operation.

## Important APIs/Data Structures
`sun50i_h616_r_pins` contains PL0 and PL1. Each pin supports GPIO input/output, `s_rsb`, and `s_i2c` functions, corresponding to SCK and SDA roles. `sun50i_h616_r_pinctrl_data` sets the pin table and `.pin_base = PL_BASE`; it does not define IRQ banks or an IO-bias variant.

## Control Flow
`sun50i_h616_r_pinctrl_probe()` calls `sunxi_pinctrl_init()` with the descriptor. The driver matches `allwinner,sun50i-h616-r-pinctrl` and is registered with `builtin_platform_driver()`.

## Dependencies
The source depends on `pinctrl-sunxi.h` and Linux init, OF, platform-device, and pinctrl headers. All runtime behavior is provided by the shared Sunxi pinctrl implementation.

## Integration Points
The driver binds to the H616 R-PIO node in device tree. It provides pinctrl states for always-on `s_rsb` or `s_i2c` consumers and basic GPIO control of PL0/PL1.

## Risks
This descriptor has no IRQ support, so device-tree consumers must not expect PL EINT lines from this controller. The small two-pin table is simple, but incorrect `PL_BASE` handling would still misnumber the pins relative to other controllers. Shared SCK/SDA pins require DTS to choose either RSB or I2C consistently.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_SUN50I_H616_R` compiling `pinctrl-sun50i-h616-r.o`. Runtime signals include binding to the H616 R-PIO compatible, PL0/PL1 visibility, and successful muxing for secure RSB or secure I2C.
