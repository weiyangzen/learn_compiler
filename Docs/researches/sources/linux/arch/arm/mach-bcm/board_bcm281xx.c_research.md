# Research: sources/linux/arch/arm/mach-bcm/board_bcm281xx.c

## Purpose
This source file primarily registers the ARM machine descriptor `BCM281XX_DT` for "BCM281xx Broadcom Application Processor" and binds platform callbacks to matching device-tree compatibles.

## Important APIs/Data Structures
Primary routines: `bcm281xx_restart`, `bcm281xx_init`, `DT_MACHINE_START`.
Named data structures: `device_node`.
Notable constants/macros: `SECWDOG_OFFSET`, `SECWDOG_RESERVED_MASK`, `SECWDOG_WD_LOAD_FLAG_MASK`, `SECWDOG_EN_MASK`, `SECWDOG_SRSTEN_MASK`, `SECWDOG_CLKS_SHIFT`, `SECWDOG_COUNT_SHIFT`.
Machine-descriptor hooks: `BCM281XX_DT` / "BCM281xx Broadcom Application Processor".

## Control Flow
Boot flow enters through the ARM machine descriptor in this file. Generic ARM startup matches compatibles and invokes the registered callbacks such as `map_io`, `init_machine`, `init_irq`, `restart`, or `smp` at the appropriate stage.

## Dependencies
Direct code dependencies: `linux/clocksource.h`, `linux/of_address.h`, `asm/mach/arch.h`, `kona_l2_cache.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-bcm` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
It integrates with the ARM machine-registration path through the machine descriptor macro and the compatible strings embedded there.
Call-level integration surfaces include `bcm281xx_restart`, `bcm281xx_init`, `DT_MACHINE_START` when those symbols are referenced from other files or callback tables.
Device-tree integration is explicit through OF helpers, device-node lookups, or compatible-table declarations.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.

## Test/Build Signals
Runtime signal: most of this code executes during early boot or board bring-up, so validation usually comes from successful kernel start-up on matching hardware or DTs.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
