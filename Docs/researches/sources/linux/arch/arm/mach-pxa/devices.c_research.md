# Research: sources/linux/arch/arm/mach-pxa/devices.c

## Purpose
- Static platform-device catalog plus registration helpers for legacy PXA systems. The file supplies resource tables, DMA masks, and small helper entry points that board files call during machine init.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa_resource_pmu`, `pxa_device_pmu`, `mci_info`, `pxa_udc_info`, `pxa25x_device_udc`, `pxa27x_device_udc`, `pxa_device_fb`, `pxa_device_ffuart`, `pxa_device_btuart`, `pxa_device_stuart`.
- The file relies heavily on `struct platform_device`/`struct resource` descriptions, which are the legacy mechanism for handing MMIO, IRQ, and board data into subsystem drivers.

## Control Flow
- Runtime behavior is centered on `pxa_register_device()`, `pxa_set_mci_info()`, `pxa_set_fb_info()`, `pxa_set_ffuart_info()`, `pxa_set_btuart_info()`, `pxa_set_stuart_info()`.
- Device-related control flow is mostly front-loaded during machine init: static resource tables are populated, then registered with the platform bus so subsystem drivers can probe later.

## Dependencies
- Local dependencies visible in this file are `udc.h`, `irqs.h`, `mfp-pxa2xx.h`, `regs-ost.h`, `reset.h`, `devices.h`, `generic.h`.
- External dependencies are mostly Linux core headers for `linux/module.h`, `linux/kernel.h`, `linux/init.h`, `linux/platform_device.h`, `linux/clkdev.h`, `linux/clk-provider.h`, `linux/dma-mapping.h`, `linux/dmaengine.h`.

## Integration Points
- The main subsystem touch points are platform-bus registrations: the static devices and resources defined here are consumed later by RTC, MMC, UART, USB, framebuffer, NAND, RNG, or audio drivers.

## Risks
- This is legacy board-file infrastructure based on static platform data. It is brittle compared with DT-driven probing because resources and policy are duplicated in code rather than described externally.

## Test/Build Signals
- Another signal is successful platform-device registration and later probe by the corresponding subsystem drivers.
