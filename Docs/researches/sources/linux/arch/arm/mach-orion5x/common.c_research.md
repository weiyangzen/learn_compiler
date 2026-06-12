# Research: sources/linux/arch/arm/mach-orion5x/common.c

## Purpose
Central Orion5x SoC support file. It installs static IO mappings, builds the clock tree, sets up MBUS windows, initializes standard peripherals, finds TCLK, handles restart, and applies a few SoC-revision-specific workarounds.

## Important APIs/Data Structures
Notable callable symbols: `orion5x_map_io`, `iotable_init`, `clk_init`, `clk_register_fixed_rate`, `orion_clkdev_init`, `orion5x_ehci0_init`, `orion5x_ehci1_init`, `orion_ehci_1_init`.
Notable structs/types: `map_desc`, `clk`, `mv643xx_eth_platform_data`, `mv_sata_platform_data`, `resource`, `platform_device`, `tag`.

## Control Flow
Early boot enters through `orion5x_map_io()` and `orion5x_init_early()`, which install static mappings, set the timer base, identify the SoC, and initialize MBUS. Later `orion5x_timer_init()` derives TCLK and starts the Orion timer, while `orion5x_init()` sets up MBUS windows, the clock tree, optional crypto support, and watchdog registration. Peripheral-specific helpers (`orion5x_ehci0_init()`, `orion5x_eth_init()`, and friends) are then called from board files.

## Dependencies
Direct include dependencies: `linux/kernel.h`, `linux/init.h`, `linux/io.h`, `linux/platform_device.h`, `linux/dma-mapping.h`, `linux/serial_8250.h`, `linux/mv643xx_i2c.h`, `linux/ata_platform.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `platform_device_register`, `orion5x_init`, `orion5x_eth_init`, `orion5x_sata_init`, `orion5x_uart0_init`, `orion5x_ehci0_init`, `mvebu_mbus_add_window_by_id`.

## Risks
Uses polling and timing-sensitive waits, which are fragile across silicon revisions and difficult to exercise automatically; touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`).
