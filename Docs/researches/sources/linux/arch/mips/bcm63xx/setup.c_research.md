# Research: sources/linux/arch/mips/bcm63xx/setup.c

## Purpose
Coordinates BCM63xx machine-level setup, reboot hooks, platform time initialization, and final device registration.

## Important APIs/Data Structures
- Key functions: `bcm63xx_machine_halt()`, `bcm6348_a1_reboot()`, `bcm63xx_machine_reboot()`, `__bcm63xx_machine_reboot()`, `plat_time_init()`, `plat_mem_setup()`, `bcm63xx_register_devices()`

## Control Flow
`plat_mem_setup()` installs reboot/halt handlers and triggers board setup. `plat_time_init()` provides the timer frequency. `bcm63xx_register_devices()` runs as an `arch_initcall()` to hand off to board-driven device registration.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/delay.h>`, `<linux/memblock.h>`, `<linux/ioport.h>`, `<linux/pm.h>`, `<asm/bmips.h>`, `<asm/bootinfo.h>`, `<asm/time.h>`, `<asm/reboot.h>`, `<asm/cacheflush.h>`, `<bcm63xx_board.h>`
- Representative call dependencies: `bcm63xx_machine_halt()` -> `pr_info()`; `bcm6348_a1_reboot()` -> `pr_info()`, `bcm_perf_readl()`, `bcm_perf_writel()`, `mdelay()`, `vectors()`, `set_c0_status()`; `bcm63xx_machine_reboot()` -> `bcm63xx_get_cpu_id()`, `bcm_perf_readl()`, `BCMCPU_IS_6348()`, `bcm_perf_writel()`, `bcm63xx_get_cpu_rev()`, `bcm6348_a1_reboot()`; `__bcm63xx_machine_reboot()` -> `bcm63xx_machine_reboot()`

## Integration Points
This file ties together PROM, CPU detection, reset handling, timer setup, and board-level registration.

## Risks
- The code writes architecture or SoC control registers directly, so ordering and constant correctness are critical.
- It trusts firmware- or flash-supplied metadata, so corrupt boot data can mis-size memory or mis-describe the board.

## Test/Build Signals
- Boot signal: this file participates in init sequencing via `arch_initcall(bcm63xx_register_devices)`.
- Runtime signal: timekeeping depends on the frequency or clocksource setup done here completing successfully.
