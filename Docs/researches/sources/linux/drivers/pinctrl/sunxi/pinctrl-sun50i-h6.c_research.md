# Research: sources/linux/drivers/pinctrl/sunxi/pinctrl-sun50i-h6.c

## Purpose
This file describes the main PIO pin controller for the Allwinner H6. It supplies pin/function metadata for main GPIO banks and integrates the H6-specific IRQ bank map and IO-bias configuration with the shared Sunxi pinctrl core.

## Important APIs/Data Structures
`h6_pins` covers PA0-PA9, PB0-PB20, PC0-PC16, PD0-PD26, PF0-PF6, PG0-PG14, and PH0-PH10. Function names include GPIO, MMC, NAND, SPI, UART, I2C, I2S variants, DMIC, SPDIF, HDMI, LCD, CSI/CCIR, TS, SIM, PWM, IR transmit, JTAG, and EMAC. `h6_irq_bank_map` maps IRQ banks to physical banks `{ 1, 5, 6, 7 }`, and `h6_pinctrl_data` sets `irq_banks = 4`, that map, `irq_read_needs_mux = true`, and `BIAS_VOLTAGE_PIO_POW_MODE_SEL`.

## Control Flow
`h6_pinctrl_probe()` calls `sunxi_pinctrl_init()` with `h6_pinctrl_data`. The driver matches `allwinner,sun50i-h6-pinctrl` and registers via `builtin_platform_driver()`.

## Dependencies
The source depends on `pinctrl-sunxi.h` and Linux module, OF, platform, and pinctrl headers. Register access, pin group exposure, GPIO operations, IRQ domain behavior, and bias programming all live in the common Sunxi code.

## Integration Points
This is the provider for H6 main PIO device-tree nodes. It serves board pinctrl states for storage, display, HDMI/audio, camera/TS, networking, serial buses, and GPIO interrupts. The IRQ map indicates that interrupt-capable banks are not simply all banks in pin-order.

## Risks
The non-contiguous IRQ bank map is a key correctness point; a sequential assumption would break EINT handling. H6 uses the power mode select bias variant and mux-state-dependent IRQ reads, so incorrect descriptor flags can affect both electrical configuration and interrupt handling. The large pin table makes peripheral-specific regressions easy when editing nearby entries.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_SUN50I_H6` compiling `pinctrl-sun50i-h6.o`. Runtime signals include binding to the H6 PIO node, working EINTs on mapped banks, correct bias behavior for voltage domains, and functional muxing for MMC, UART, SPI, I2C, HDMI/display, audio, CSI, and EMAC users.
