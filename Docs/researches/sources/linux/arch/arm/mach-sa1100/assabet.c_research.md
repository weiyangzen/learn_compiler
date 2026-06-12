# Research: sources/linux/arch/arm/mach-sa1100/assabet.c

## Purpose
linux/arch/arm/mach-sa1100/assabet.c Author: Nicolas Pitre This file contains all Assabet-specific tweaks.

## Important APIs/Data Structures
- functions: ASSABET_BCR_frob, assabet_init_gpio, adv7171_start, adv7171_stop, adv7171_send, adv7171_write, adv7171_sleep, assabet_codec_reset
- data structures: gpio_chip, mtd_partition, flash_platform_data, resource, ucb1x00_plat_data, mcp_plat_data, sa1100fb_mach_info, gpiod_lookup_table
- static tables/arrays: assabet_partitions, assabet_flash_resources, neponset_resources, assabet_cf_vcc_consumers, assabet_keys_buttons
- macros/constants: ASSABET_BCR_DB1110, ASSABET_BCR_DB1111, RST_UCB1X00, RST_UDA1341, RST_ADV7171, SDA, SCK, MOD

## Control Flow
The main callable path is organized around ASSABET_BCR_frob, assabet_init_gpio, adv7171_start, adv7171_stop, adv7171_send. Registration hooks such as ASSABET connect the file into kernel init or machine-description dispatch. Initialization first establishes static MMIO mappings and only then performs SoC identification or peripheral registration against those virtual addresses.

## Dependencies
- include dependencies: <linux/init.h>, <linux/kernel.h>, <linux/module.h>, <linux/errno.h>, <linux/gpio/driver.h>, <linux/gpio/gpio-reg.h>, <linux/gpio/machine.h>, <linux/gpio_keys.h>, <linux/ioport.h>, <linux/platform_data/sa11x0-serial.h>, <linux/regulator/fixed.h>, <linux/regulator/machine.h>
- relies on Linux MMIO accessors and SoC virtual/physical address macros
- depends on ARM machine-description infrastructure from `asm/mach/arch.h`
- depends on the platform bus and static device registration model

## Integration Points
- init or machine hooks: ASSABET
- contributes GPIO lookup mappings that other drivers consume by logical function name
- exports symbols for reuse elsewhere: SCR_value, ASSABET_BCR_frob, assabet_uda1341_reset

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- Register save/restore order matters; mismatched sequencing can leave clocks, wake masks, or interrupt controllers in a partially restored state.
- GPIO numbering and active polarity are board-specific, so stale assumptions can invert power rails, reset lines, or key scanning logic.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- Boot-time signals include the machine matching correctly, devices probing, and board-specific resources appearing without registration errors.
- Early failures usually show up as boot hangs, bad register reads, or peripheral probe errors because this code sits near MMIO setup.
