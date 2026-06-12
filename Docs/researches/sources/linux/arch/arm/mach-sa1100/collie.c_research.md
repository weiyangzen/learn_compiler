# Research: sources/linux/arch/arm/mach-sa1100/collie.c

## Purpose
linux/arch/arm/mach-sa1100/collie.c May be copied or modified under the terms of the GNU General Public License. See linux/COPYING for more information. This file contains all Collie-specific tweaks.

## Important APIs/Data Structures
- functions: collie_uart_set_mctrl, collie_uart_get_mctrl, collie_uart_probe, collie_uart_init, collie_flash_init, collie_set_vpp, collie_flash_exit, collie_init
- data structures: resource, scoop_config, platform_device, scoop_pcmcia_dev, scoop_pcmcia_config, ucb1x00_plat_data, mcp_plat_data, gpiod_lookup_table
- static tables/arrays: collie_scoop_resources, collie_pcmcia_scoop, locomo_resources, collie_gpio_keys, collie_partitions, collie_flash_resources

## Control Flow
The main callable path is organized around collie_uart_set_mctrl, collie_uart_get_mctrl, collie_uart_probe, collie_uart_init, collie_flash_init. Registration hooks such as COLLIE, collie_uart_init connect the file into kernel init or machine-description dispatch. Initialization first establishes static MMIO mappings and only then performs SoC identification or peripheral registration against those virtual addresses. Runtime setup largely consists of constructing static device descriptors and registering them with the relevant platform, I2C, or SPI core.

## Dependencies
- include dependencies: <linux/init.h>, <linux/kernel.h>, <linux/tty.h>, <linux/delay.h>, <linux/platform_data/sa11x0-serial.h>, <linux/platform_device.h>, <linux/mfd/ucb1x00.h>, <linux/mtd/mtd.h>, <linux/mtd/partitions.h>, <linux/timer.h>, <linux/gpio_keys.h>, <linux/input.h>
- depends on ARM machine-description infrastructure from `asm/mach/arch.h`
- depends on the platform bus and static device registration model

## Integration Points
- init or machine hooks: COLLIE, collie_uart_init
- contributes GPIO lookup mappings that other drivers consume by logical function name

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- GPIO numbering and active polarity are board-specific, so stale assumptions can invert power rails, reset lines, or key scanning logic.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- Boot-time signals include the machine matching correctly, devices probing, and board-specific resources appearing without registration errors.
- Early failures usually show up as boot hangs, bad register reads, or peripheral probe errors because this code sits near MMIO setup.
