# Research: sources/linux/arch/arm/mach-sa1100/generic.h

## Purpose
Header that centralizes linux/arch/arm/mach-sa1100/generic.h Author: Nicolas Pitre.

## Important APIs/Data Structures
- exported declarations: sa1100_timer_init, sa1100_map_io, sa1100_init_irq, sa1100_init_gpio, sa11x0_restart, sa11x0_init_late, sa1110_mb_enable, sa1110_mb_disable
- data structures: flash_platform_data, resource, mcp_plat_data, sa1100fb_mach_info, gpiod_lookup_table, fixed_voltage_config, regulator_consumer_supply
- macros/constants: SET_BANK

## Control Flow
There is no runtime logic in the header itself. Its flow effect comes from callers including it, then invoking declarations such as sa1100_timer_init, sa1100_map_io, sa1100_init_irq, sa1100_init_gpio, sa11x0_restart or expanding its macros at compile time.

## Dependencies
- include dependencies: <linux/cpufreq.h>, <linux/reboot.h>

## Integration Points
- included by peer machine files that call or implement: sa1100_timer_init, sa1100_map_io, sa1100_init_irq, sa1100_init_gpio, sa11x0_restart, sa11x0_init_late, sa1110_mb_enable, sa1110_mb_disable

## Risks
- These definitions are widely reused by platform code, so an apparently local macro or declaration change can silently skew register addressing, IRQ numbering, or callback contracts across many call sites.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- This file is validated indirectly when dependent translation units compile and when macro users resolve to the expected addresses, IRQs, or declarations.
