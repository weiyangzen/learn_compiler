# Research: sources/linux/arch/arm/mach-pxa/am200epd.c

## Purpose
- Legacy Gumstix carrier-board glue for the AM200 E-Ink prototype kit. It allocates GPIOs, sizes a borrowed LCD framebuffer for metronomefb, and publishes the board callbacks consumed by the display driver.

## Important APIs/Data Structures
- Prominent symbols in this file include `am200_init_gpio_regs`, `am200_cleanup`, `am200_share_video_mem`, `am200_unshare_video_mem`, `am200_fb_notifier_callback`, `am200_setup_fb`, `am200_get_panel_type`, `am200_setup_irq`, `am200_set_rst`, `am200_set_stdby`.
- The file relies heavily on `struct platform_device`/`struct resource` descriptions, which are the legacy mechanism for handing MMIO, IRQ, and board data into subsystem drivers.

## Control Flow
- Runtime behavior is centered on `am200_init_gpio_regs()`, `am200_cleanup()`, `am200_share_video_mem()`, `am200_unshare_video_mem()`, `am200_fb_notifier_callback()`, `am200_presetup_fb()`.

## Dependencies
- Local dependencies visible in this file are `pxa25x.h`, `gumstix.h`, `generic.h`.
- External dependencies are mostly Linux core headers for `linux/module.h`, `linux/kernel.h`, `linux/errno.h`, `linux/string.h`, `linux/delay.h`, `linux/interrupt.h`, `linux/fb.h`, `linux/init.h`.

## Integration Points
- The main subsystem touch points are platform-bus registrations: the static devices and resources defined here are consumed later by RTC, MMC, UART, USB, framebuffer, NAND, RNG, or audio drivers.

## Risks
- GPIO-heavy board code assumes the documented wiring is exact. Wrong pin mux, polarity, or carrier-board population will surface as hangs, probe failures, or hard-to-debug peripheral behavior.
- This is legacy board-file infrastructure based on static platform data. It is brittle compared with DT-driven probing because resources and policy are duplicated in code rather than described externally.

## Test/Build Signals
- Another signal is successful platform-device registration and later probe by the corresponding subsystem drivers.
