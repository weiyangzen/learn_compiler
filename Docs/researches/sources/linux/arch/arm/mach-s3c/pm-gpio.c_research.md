# Research: sources/linux/arch/arm/mach-s3c/pm-gpio.c

## Purpose
PM GPIO helpers.

## Important APIs/Data Structures
- functions: samsung_gpio_pm_1bit_save, samsung_gpio_pm_1bit_resume, samsung_gpio_pm_2bit_save, is_sfn, is_in, is_out, samsung_gpio_pm_2bit_resume, samsung_gpio_pm_4bit_save
- data structures: samsung_gpio_pm, samsung_gpio_chip
- macros/constants: OFFS_CON, OFFS_DAT, OFFS_UP

## Control Flow
The main callable path is organized around samsung_gpio_pm_1bit_save, samsung_gpio_pm_1bit_resume, samsung_gpio_pm_2bit_save, is_sfn, is_in. Most state transitions are explicit MMIO read/modify/write sequences over controller registers rather than indirect helper APIs.

## Dependencies
- include dependencies: <linux/kernel.h>, <linux/device.h>, <linux/init.h>, <linux/io.h>, <linux/gpio.h>, "gpio-samsung.h", "gpio-core.h", "pm.h"
- relies on Linux MMIO accessors and SoC virtual/physical address macros

## Integration Points
- integration is local: nearby machine files include or link this unit to complete board support

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- Register save/restore order matters; mismatched sequencing can leave clocks, wake masks, or interrupt controllers in a partially restored state.
- GPIO numbering and active polarity are board-specific, so stale assumptions can invert power rails, reset lines, or key scanning logic.

## Test/Build Signals
- Basic build coverage is that `pm-gpio.c` compiles and links with callers of samsung_gpio_pm_1bit_save, samsung_gpio_pm_1bit_resume, samsung_gpio_pm_2bit_save, is_sfn.
