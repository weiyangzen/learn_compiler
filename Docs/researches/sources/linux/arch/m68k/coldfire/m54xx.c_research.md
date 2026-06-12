# Research: sources/linux/arch/m68k/coldfire/m54xx.c

## Purpose
This file is the BSP layer for ColdFire 54xx boards. It defines a small clock alias table, configures PSC UART pins and I2C muxing, installs a GPT-based watchdog reset hook, and chooses the timer backend.

## Important APIs/Data Structures
- `m54xx_clk_lookup[]`: clock aliases for PLL, system clock, slice timers, UARTs, and I2C.
- `m54xx_uarts_init()`: enables PSC pin routing for four serial ports.
- `m54xx_i2c_init()`: assigns FEC/I2C/IRQ pins to I2C usage.
- `mcf54xx_reset()`: disables interrupts and arms the GPT watchdog for reset.
- `config_BSP()`: machine setup entry.

## Control Flow
`config_BSP()` installs `mach_reset = mcf54xx_reset`, selects the timer backend with `mach_sched_init`, configures UART and I2C pins, and registers the clock aliases. The reset path simply arms the watchdog and relies on hardware to complete the reset.

## Dependencies
The file depends on 54xx-specific GPIO and GPT watchdog registers, generic clock support, optional MMU headers at build time, and the slice-timer or other timer backend selected by configuration.

## Integration Points
It integrates with the common ColdFire timer layer, serial drivers using PSC pins, and the generic clock framework. The `mach_reset` hook is the main architecture integration point.

## Risks
The reset path does not loop or confirm success, so failure in GPT watchdog hardware would leave the CPU in an undefined state after interrupts are disabled. The file also assumes a fixed PSC pin assignment across supported boards.

## Test/Build Signals
- Built for `CONFIG_M54xx`.
- Runtime validation includes working serial ports, I2C pin routing, timer startup, and successful reset behavior.
- No direct tests are present.
