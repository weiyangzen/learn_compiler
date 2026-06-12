# Research: sources/linux/arch/arm/mach-pxa/gumstix.c

## Purpose
- Legacy machine file for Gumstix PXA25x systems. It sets up flash, UARTs, optional MMC/USB/Bluetooth helpers, and dispatches expansion-board initialization before publishing the board `MACHINE_START` block.

## Important APIs/Data Structures
- Prominent symbols in this file include `gumstix_udc_init`, `gumstix_setup_bt_clock`, `gumstix_bluetooth_init`, `flash_resource`, `gumstix_flash_data`, `gumstix_flash_device`, `gumstix_mci_platform_data`.
- The file relies heavily on `struct platform_device`/`struct resource` descriptions, which are the legacy mechanism for handing MMIO, IRQ, and board data into subsystem drivers.

## Control Flow
- Runtime behavior is centered on `gumstix_mmc_init()`, `gumstix_udc_init()`, `gumstix_setup_bt_clock()`, `gumstix_bluetooth_init()`, `__attribute__()`, `carrier_board_init()`.
- The file terminates in a machine descriptor that binds `map_io`, `init_irq`, timer, machine-init, or restart callbacks into the ARM boot sequence.
- Device-related control flow is mostly front-loaded during machine init: static resource tables are populated, then registered with the platform bus so subsystem drivers can probe later.
- Build-time/boot-time handoff points present here include legacy machine descriptor.

## Dependencies
- Local dependencies visible in this file are `pxa25x.h`, `udc.h`, `gumstix.h`, `devices.h`, `generic.h`.
- External dependencies are mostly Linux core headers for `linux/module.h`, `linux/kernel.h`, `linux/init.h`, `linux/platform_device.h`, `linux/interrupt.h`, `linux/delay.h`, `linux/mtd/mtd.h`, `linux/mtd/partitions.h`.

## Integration Points
- It integrates at the board-description boundary by publishing a `MACHINE_START` block for non-DT boots.
- The main subsystem touch points are platform-bus registrations: the static devices and resources defined here are consumed later by RTC, MMC, UART, USB, framebuffer, NAND, RNG, or audio drivers.

## Risks
- GPIO-heavy board code assumes the documented wiring is exact. Wrong pin mux, polarity, or carrier-board population will surface as hangs, probe failures, or hard-to-debug peripheral behavior.
- This is legacy board-file infrastructure based on static platform data. It is brittle compared with DT-driven probing because resources and policy are duplicated in code rather than described externally.

## Test/Build Signals
- Observable build/boot signal comes from the early hook points in this file: legacy machine descriptor.
- A practical runtime signal is successful boot far enough for the machine descriptor to hand control to timer, IRQ, and device init callbacks.
- Another signal is successful platform-device registration and later probe by the corresponding subsystem drivers.
