# Research: sources/linux/arch/arm/mach-bcm/board_bcm21664.c

## Purpose
This source file primarily registers the ARM machine descriptor `BCM21664_DT` for "BCM21664 Broadcom Application Processor" and binds platform callbacks to matching device-tree compatibles.

## Important APIs/Data Structures
Primary routines: `bcm21664_init`, `DT_MACHINE_START`.
Machine-descriptor hooks: `BCM21664_DT` / "BCM21664 Broadcom Application Processor".

## Control Flow
Boot flow enters through the ARM machine descriptor in this file. Generic ARM startup matches compatibles and invokes the registered callbacks such as `map_io`, `init_machine`, `init_irq`, `restart`, or `smp` at the appropriate stage.

## Dependencies
Direct code dependencies: `asm/mach/arch.h`, `kona_l2_cache.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-bcm` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
It integrates with the ARM machine-registration path through the machine descriptor macro and the compatible strings embedded there.
Call-level integration surfaces include `bcm21664_init`, `DT_MACHINE_START` when those symbols are referenced from other files or callback tables.

## Risks
- The main risk is tight coupling to neighboring machine code and ARM platform conventions that are only loosely enforced by the type system.

## Test/Build Signals
Runtime signal: most of this code executes during early boot or board bring-up, so validation usually comes from successful kernel start-up on matching hardware or DTs.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
