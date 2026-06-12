# Research: sources/linux/arch/arm/mach-orion5x/mv2120-setup.c

## Purpose
Legacy board file for the HP Media Vault mv2120/mv5100. It binds Ethernet/SATA/flash/buttons/RTC/LEDs/power-off GPIOs to the Orion5x core and declares the final `MACHINE_START` descriptor.

## Important APIs/Data Structures
Notable callable symbols: `ARRAY_SIZE`, `mv2120_power_off`, `pr_info`, `gpio_set_value`, `mv2120_init`, `orion5x_init`, `orion5x_mpp_conf`, `orion5x_ehci0_init`.
Notable structs/types: `mv643xx_eth_platform_data`, `mv_sata_platform_data`, `mtd_partition`, `physmap_flash_data`, `resource`, `platform_device`, `gpio_keys_button`, `gpio_keys_platform_data`.
Notable constants/macros: `MV2120_NOR_BOOT_BASE`, `MV2120_NOR_BOOT_SIZE`, `MV2120_GPIO_RTC_IRQ`, `MV2120_GPIO_KEY_RESET`, `MV2120_GPIO_KEY_POWER`, `MV2120_GPIO_POWER_OFF`.

## Control Flow
Machine init uses the common Orion entry points, configures the board MPP table, enables EHCI/Ethernet/I2C/SATA/UART/XOR, exposes boot flash through MBUS, registers buttons/RTC/LEDs, and conditionally installs a GPIO-based power-off hook. There is no separate PCI init path because this board file does not enumerate add-in PCI devices.

## Dependencies
Direct include dependencies: `linux/gpio.h`, `linux/gpio/machine.h`, `linux/kernel.h`, `linux/init.h`, `linux/platform_device.h`, `linux/irq.h`, `linux/mtd/physmap.h`, `linux/mv643xx_eth.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `platform_device_register`, `i2c_register_board_info`, `register_platform_power_off`, `MACHINE_START`, `orion5x_init`, `orion5x_eth_init`, `orion5x_sata_init`, `orion5x_uart0_init`.

## Risks
Depends on many best-effort gpio requests; partial failures often only log errors and leave degraded board features.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); provides an ARM machine descriptor.
