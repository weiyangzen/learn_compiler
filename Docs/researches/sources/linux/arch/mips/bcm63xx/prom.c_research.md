# Research: sources/linux/arch/mips/bcm63xx/prom.c

## Purpose
Performs very early BCM63xx PROM/bootloader handoff and prepares the architecture for later platform setup.

## Important APIs/Data Structures
- Key functions: `prom_init()`

## Control Flow
The file is centered on `prom_init()`, which translates bootloader state into Linux-visible machine setup data before normal platform init begins.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/memblock.h>`, `<linux/smp.h>`, `<asm/bootinfo.h>`, `<asm/bmips.h>`, `<asm/smp-ops.h>`, `<asm/mipsregs.h>`, `<bcm63xx_board.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_io.h>`, `<bcm63xx_regs.h>`
- Representative call dependencies: `prom_init()` -> `BMIPS_GET_CBR()`, `bcm63xx_cpu_init()`, `bcm_wdt_writel()`, `BCMCPU_IS_3368()`, `BCMCPU_IS_6328()`, `BCMCPU_IS_6338()`

## Integration Points
Feeds BCM63xx `setup.c` and board setup with the earliest boot parameters.

## Risks
- It trusts firmware- or flash-supplied metadata, so corrupt boot data can mis-size memory or mis-describe the board.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
