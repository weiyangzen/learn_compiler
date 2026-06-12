# Research: sources/linux/arch/arm/mach-pxa/spitz.c

## Purpose
This is the board-support file for Sharp Spitz, Borzoi, and Akita handhelds. It assembles the machine description, GPIO map, platform devices, software nodes, storage layout, and reboot/power-off handling for those PXA27x systems.

## Important APIs/Data Structures
- Machine entry points are `spitz_init()`, `spitz_fixup()`, `spitz_restart()`, and the three `MACHINE_START()` blocks.
- Subsystem setup is factored into helpers such as `spitz_scoop_init()`, `spitz_mkp_init()`, `spitz_keys_init()`, `spitz_leds_init()`, `spitz_spi_init()`, `spitz_mmc_init()`, `spitz_lcd_init()`, `spitz_nand_init()`, `spitz_nor_init()`, `spitz_i2c_init()`, and `spitz_audio_init()`.
- Platform data and software-node tables describe SCOOP, keypad, LEDs, SPI touchscreen/LCD, MMC, OHCI, NAND/NOR flash, I2C peripherals, and audio wiring.

## Control Flow
Boot enters through the selected machine descriptor, then `spitz_init()` configures GPIO muxing, UARTs, restart/power-off hooks, and hands off to the per-device init helpers. Those helpers register software nodes or platform devices and wire PXA subsystem callbacks such as MMC, USB host, LCD, and I2C power hooks. `spitz_fixup()` handles boot-parameter persistence and memory registration, while `spitz_restart()` forces the board reset/power path.

## Dependencies
The file depends on a large slice of legacy PXA board infrastructure: PXA UART/MMC/OHCI/LCD setup APIs, SCOOP hardware support, software nodes, MTD partition/platform data, SPI/I2C board descriptors, Sharp parameter storage, and the board-local headers `spitz.h`, `sharpsl_pm.h`, and `smemc.h`.

## Integration Points
It integrates almost every board-specific peripheral driver by supplying platform data or firmware-node properties. It also hands power management off to `spitz_pm.c` through the SharpSL PM device and ties boot-time machine registration into the ARM `MACHINE_START` infrastructure.

## Risks
Most wiring is hard-coded: GPIO numbers, partitions, regulator consumers, and software-node property names. Regressions are likely if a driver changes its expected platform data contract, and the amount of board-specific setup makes DT migration assumptions especially fragile.

## Test/Build Signals
Built as part of the Spitz machine support, not as a loadable driver. Signals include successful machine boot, registration of the expected platform devices, and working board peripherals across the three Sharp variants.
