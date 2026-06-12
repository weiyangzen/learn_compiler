# Research: sources/linux/arch/arm/mach-pxa/reset.c

## Purpose
- Restart implementation for legacy PXA systems. It supports soft restart, GPIO-driven reset hardware, and watchdog-based hard reset sequences.

## Important APIs/Data Structures
- Prominent symbols in this file include `do_hw_reset`, `init_gpio_reset`, `do_gpio_reset`, `pxa_restart`.

## Control Flow
- Runtime behavior is centered on `init_gpio_reset()`, `do_gpio_reset()`, `do_hw_reset()`, `pxa_restart()`.

## Dependencies
- Local dependencies visible in this file are `regs-ost.h`, `reset.h`, `smemc.h`, `generic.h`.
- External dependencies are mostly Linux core headers for `linux/kernel.h`, `linux/module.h`, `linux/delay.h`, `linux/gpio.h`, `linux/io.h`, `asm/proc-fns.h`, `asm/system_misc.h`, `regs-ost.h`.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- GPIO-heavy board code assumes the documented wiring is exact. Wrong pin mux, polarity, or carrier-board population will surface as hangs, probe failures, or hard-to-debug peripheral behavior.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
