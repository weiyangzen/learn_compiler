# Research: sources/linux/arch/arm/mach-omap1/gpio15xx.c

## Purpose
Registers the OMAP15xx GPIO controllers as platform devices early enough for board files to consume the generic GPIO API during machine initialization.

## Important APIs/Data Structures
- `omap15xx_mpu_gpio_resources` and `omap15xx_gpio_resources`: memory/IRQ resources for MPUIO and the first GPIO bank.
- `omap_gpio_reg_offs` descriptions for MPUIO and main GPIO registers.
- `omap_gpio_platform_data` and `platform_device` instances for controller IDs 0 and 1.

## Control Flow
- `omap15xx_gpio_init()` checks `cpu_is_omap15xx()` and, if true, registers both platform devices.
- The function is a `postcore_initcall`, intentionally running before board `init_machine` hooks touch GPIOs.

## Dependencies
- Depends on `irqs.h` for IRQ numbers and generic OMAP GPIO platform-data definitions.
- Consumed indirectly by every OMAP15xx board file that calls `gpiod_get()` or otherwise expects the GPIO chip to exist during init.

## Integration Points
- The board files rely on the labels and controller IDs established here when they populate GPIO lookup tables.

## Risks
- Early init ordering is the central concern; if this runs too late, board init code sees missing GPIO providers.
- Register offsets are encoded directly, so an incorrect offset map breaks all GPIO operations for the SoC class.

## Test/Build Signals
- Build signal is successful registration of `omap_gpio` devices on 15xx builds.
- Runtime signal is that board init can obtain GPIO descriptors before generic driver probe has progressed very far.
