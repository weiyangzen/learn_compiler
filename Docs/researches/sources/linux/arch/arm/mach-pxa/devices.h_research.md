# Research: sources/linux/arch/arm/mach-pxa/devices.h

## Purpose
- Public declarations for the platform-device catalog and registration helpers implemented in `devices.c`.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa_set_i2c_info`, `pxa27x_set_i2c_power_info`, `pxa3xx_set_i2c_power_info`, `PDMA_FILTER_PARAM`, `pxa_device_pmu`, `pxa3xx_device_mci2`, `pxa3xx_device_mci3`, `pxa25x_device_udc`, `pxa27x_device_udc`, `pxa_device_fb`.
- The file relies heavily on `struct platform_device`/`struct resource` descriptions, which are the legacy mechanism for handing MMIO, IRQ, and board data into subsystem drivers.

## Control Flow
- This header has no runtime control flow of its own. Its effect is indirect: including translation units use these macros and prototypes to decide register layout, pin setup, IRQ numbering, or restart/PM behavior.

## Dependencies
- The file has no meaningful local include graph beyond the standard kernel build environment.

## Integration Points
- The main subsystem touch points are platform-bus registrations: the static devices and resources defined here are consumed later by RTC, MMC, UART, USB, framebuffer, NAND, RNG, or audio drivers.

## Risks
- This is legacy board-file infrastructure based on static platform data. It is brittle compared with DT-driven probing because resources and policy are duplicated in code rather than described externally.
- Header drift is a real risk: a stale macro or prototype silently propagates wrong register offsets or ABI expectations into every consumer at compile time.

## Test/Build Signals
- Another signal is successful platform-device registration and later probe by the corresponding subsystem drivers.
