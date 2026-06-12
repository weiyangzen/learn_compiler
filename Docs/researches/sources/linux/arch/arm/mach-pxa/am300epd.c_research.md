# Research: sources/linux/arch/arm/mach-pxa/am300epd.c

## Purpose
- Legacy Gumstix carrier-board glue for the AM300 Broadsheet EPD kit. It wires a 16-bit GPIO data bus, reset/control GPIOs, IRQ handling, and framebuffer geometry into the `broadsheetfb` platform interface.

## Important APIs/Data Structures
- Prominent symbols in this file include `am300_wait_event`, `am300_init_gpio_regs`, `am300_init_board`, `am300_cleanup`, `am300_set_hdb`, `am300_set_ctl`, `am300_get_panel_type`, `am300_setup_irq`, `am300_board`, `PWR_GPIO_PIN`.
- The file relies heavily on `struct platform_device`/`struct resource` descriptions, which are the legacy mechanism for handing MMIO, IRQ, and board data into subsystem drivers.

## Control Flow
- Runtime behavior is centered on `am300_wait_event()`, `am300_init_gpio_regs()`, `am300_init_board()`, `am300_cleanup()`, `am300_get_hdb()`, `am300_set_hdb()`.

## Dependencies
- Local dependencies visible in this file are `gumstix.h`, `mfp-pxa25x.h`, `irqs.h`, `generic.h`.
- External dependencies are mostly Linux core headers for `linux/module.h`, `linux/kernel.h`, `linux/errno.h`, `linux/string.h`, `linux/delay.h`, `linux/interrupt.h`, `linux/fb.h`, `linux/init.h`.

## Integration Points
- The main subsystem touch points are platform-bus registrations: the static devices and resources defined here are consumed later by RTC, MMC, UART, USB, framebuffer, NAND, RNG, or audio drivers.

## Risks
- GPIO-heavy board code assumes the documented wiring is exact. Wrong pin mux, polarity, or carrier-board population will surface as hangs, probe failures, or hard-to-debug peripheral behavior.
- This is legacy board-file infrastructure based on static platform data. It is brittle compared with DT-driven probing because resources and policy are duplicated in code rather than described externally.

## Test/Build Signals
- Another signal is successful platform-device registration and later probe by the corresponding subsystem drivers.
