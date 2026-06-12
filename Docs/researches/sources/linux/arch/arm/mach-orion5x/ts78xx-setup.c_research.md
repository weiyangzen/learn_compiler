# Research: sources/linux/arch/arm/mach-orion5x/ts78xx-setup.c

## Purpose
- Legacy Orion5x board file for the TS-78xx family. It maps the FPGA window, describes board-local devices such as RTC, NAND, RNG, LEDs, and Ethernet/SATA, and publishes the `MACHINE_START` hook used by non-device-tree boots.

## Important APIs/Data Structures
- Prominent symbols in this file include `ts78xx_ts_rtc_load`, `ts78xx_ts_rtc_unload`, `ts78xx_ts_nand_cmd_ctrl`, `ts78xx_ts_nand_dev_ready`, `ts78xx_ts_nand_write_buf`, `ts78xx_ts_nand_read_buf`, `ts78xx_ts_nand_load`, `ts78xx_ts_nand_unload`, `ts78xx_ts_rng_load`, `ts78xx_ts_rng_unload`.
- The file relies heavily on `struct platform_device`/`struct resource` descriptions, which are the legacy mechanism for handing MMIO, IRQ, and board data into subsystem drivers.

## Control Flow
- Runtime behavior is centered on `ts78xx_map_io()`, `ts78xx_ts_rtc_load()`, `ts78xx_ts_rtc_unload()`, `ts78xx_ts_nand_cmd_ctrl()`, `ts78xx_ts_nand_dev_ready()`, `ts78xx_ts_nand_write_buf()`.
- The file terminates in a machine descriptor that binds `map_io`, `init_irq`, timer, machine-init, or restart callbacks into the ARM boot sequence.
- Device-related control flow is mostly front-loaded during machine init: static resource tables are populated, then registered with the platform bus so subsystem drivers can probe later.
- Build-time/boot-time handoff points present here include legacy machine descriptor.

## Dependencies
- Local dependencies visible in this file are `common.h`, `mpp.h`, `orion5x.h`, `ts78xx-fpga.h`.
- External dependencies are mostly Linux core headers for `linux/kernel.h`, `linux/init.h`, `linux/sysfs.h`, `linux/platform_device.h`, `linux/mv643xx_eth.h`, `linux/ata_platform.h`, `linux/mtd/platnand.h`, `linux/timeriomem-rng.h`.

## Integration Points
- It integrates at the board-description boundary by publishing a `MACHINE_START` block for non-DT boots.
- The main subsystem touch points are platform-bus registrations: the static devices and resources defined here are consumed later by RTC, MMC, UART, USB, framebuffer, NAND, RNG, or audio drivers.

## Risks
- The file is tightly coupled to fixed MMIO addresses and register bit layouts. Any silicon variant mismatch or stale register definition can fail very early and usually without graceful recovery.
- This is legacy board-file infrastructure based on static platform data. It is brittle compared with DT-driven probing because resources and policy are duplicated in code rather than described externally.

## Test/Build Signals
- Observable build/boot signal comes from the early hook points in this file: legacy machine descriptor.
- A practical runtime signal is successful boot far enough for the machine descriptor to hand control to timer, IRQ, and device init callbacks.
- Another signal is successful platform-device registration and later probe by the corresponding subsystem drivers.
