# Research: sources/linux/arch/mips/bcm63xx/dev-flash.c

## Purpose
Detects BCM63xx flash type and registers the flash mapping with resources derived from the SoC chip-select layout.

## Important APIs/Data Structures
- Key functions: `bcm63xx_detect_flash_type()`, `bcm63xx_flash_register()`
- Data structures/types: `struct mtd_partition`, `struct physmap_flash_data`, `struct resource`, `struct platform_device`

## Control Flow
`bcm63xx_detect_flash_type()` inspects CPU/strap state to decide the flash access mode. `bcm63xx_flash_register()` then sets resources and publishes the corresponding platform device.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/platform_device.h>`, `<linux/mtd/mtd.h>`, `<linux/mtd/partitions.h>`, `<linux/mtd/physmap.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_dev_flash.h>`, `<bcm63xx_regs.h>`, `<bcm63xx_io.h>`
- Representative call dependencies: `bcm63xx_detect_flash_type()` -> `bcm63xx_get_cpu_id()`, `bcm_misc_readl()`, `bcm_gpio_readl()`; `bcm63xx_flash_register()` -> `bcm63xx_detect_flash_type()`, `select()`, `bcm_mpi_readl()`, `MPI_CSBASE_REG()`, `platform_device_register()`, `pr_warn()`

## Integration Points
Consumes chip-select and CPU information and feeds MTD probing.

## Risks
- Resource or platform-data mistakes may not fail here immediately; they often surface later as driver probe failures.

## Test/Build Signals
- Runtime signal: successful boot should expose the registered platform devices to their drivers.
