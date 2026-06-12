# Research: sources/linux/arch/arm/mach-orion5x/net2big-setup.c

## Purpose
Legacy board file for the LaCie 2Big Network. It adds SATA power sequencing, specialized LED behavior, rocker-switch/button inputs, I2C devices, NOR flash, and a GPIO-based power-off method on top of the Orion5x common helpers.

## Important APIs/Data Structures
Notable callable symbols: `net2big_sata_power_init`, `orion_gpio_set_valid`, `gpio_request`, `gpio_direction_input`, `gpio_free`, `pr_err`, `gpio_direction_output`, `gpio_get_value`.
Notable structs/types: `mtd_partition`, `physmap_flash_data`, `resource`, `platform_device`, `mv643xx_eth_platform_data`, `i2c_board_info`, `mv_sata_platform_data`, `gpio_led`.
Notable constants/macros: `NET2BIG_NOR_BOOT_BASE`, `NET2BIG_NOR_BOOT_SIZE`, `NET2BIG_GPIO_SATA_POWER_REQ`, `NET2BIG_GPIO_SATA0_POWER`, `NET2BIG_GPIO_SATA1_POWER`, `NET2BIG_GPIO_PWR_RED_LED`, `NET2BIG_GPIO_PWR_BLUE_LED`, `NET2BIG_GPIO_PWR_LED_BLINK_STOP`.

## Control Flow
Machine init first runs `orion5x_init()`, applies the board MPP plan, powers SATA disks through `net2big_sata_power_init()`, and then brings up EHCI, Ethernet, I2C, UART, XOR, SATA, flash, keys, LEDs, and I2C peripheral registrations. `net2big_power_off()` is only installed if the dedicated power-off GPIO can be requested and driven as an output.

## Dependencies
Direct include dependencies: `linux/kernel.h`, `linux/init.h`, `linux/platform_device.h`, `linux/mtd/physmap.h`, `linux/mv643xx_eth.h`, `linux/leds.h`, `linux/gpio_keys.h`, `linux/input.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `platform_device_register`, `i2c_register_board_info`, `register_platform_power_off`, `MACHINE_START`, `orion5x_init`, `orion5x_eth_init`, `orion5x_sata_init`, `orion5x_uart0_init`.

## Risks
Depends on many best-effort gpio requests; partial failures often only log errors and leave degraded board features; uses polling and timing-sensitive waits, which are fragile across silicon revisions and difficult to exercise automatically.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); provides an ARM machine descriptor.
