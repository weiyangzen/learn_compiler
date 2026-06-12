# Research: sources/linux/arch/arm/mach-sa1100/h3xxx.c

## Purpose
Support for Compaq iPAQ H3100 and H3600 handheld computers (common code) Copyright (c) 2000,1 Compaq Computer Corporation. (Author: Jamey Hicks) Copyright (c) 2009 Dmitry Artamonow <mad_soft@inbox.ru>.

## Important APIs/Data Structures
- functions: h3xxx_set_vpp, h3xxx_flash_init, h3xxx_flash_exit, h3xxx_uart_pm, h3xxx_uart_set_wake, h3xxx_mach_init, h3xxx_map_io
- data structures: mtd_partition, flash_platform_data, resource, sa1100_port_fns, gpiod_lookup_table, htc_egpio_chip, htc_egpio_platform_data, platform_device
- static tables/arrays: h3xxx_partitions, egpio_resources, egpio_chips, h3xxx_button_table, h3xxx_micro_resources

## Control Flow
The main callable path is organized around h3xxx_set_vpp, h3xxx_flash_init, h3xxx_flash_exit, h3xxx_uart_pm, h3xxx_uart_set_wake. Initialization first establishes static MMIO mappings and only then performs SoC identification or peripheral registration against those virtual addresses. Runtime setup largely consists of constructing static device descriptors and registering them with the relevant platform, I2C, or SPI core.

## Dependencies
- include dependencies: <linux/kernel.h>, <linux/gpio/machine.h>, <linux/gpio.h>, <linux/gpio_keys.h>, <linux/input.h>, <linux/mtd/mtd.h>, <linux/mtd/partitions.h>, <linux/platform_data/gpio-htc-egpio.h>, <linux/platform_data/sa11x0-serial.h>, <linux/platform_device.h>, <linux/serial_core.h>, <asm/mach/flash.h>
- depends on the platform bus and static device registration model

## Integration Points
- contributes GPIO lookup mappings that other drivers consume by logical function name

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- GPIO numbering and active polarity are board-specific, so stale assumptions can invert power rails, reset lines, or key scanning logic.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- Boot-time signals include the machine matching correctly, devices probing, and board-specific resources appearing without registration errors.
- Early failures usually show up as boot hangs, bad register reads, or peripheral probe errors because this code sits near MMIO setup.
