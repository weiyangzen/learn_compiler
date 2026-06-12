# Research: sources/linux/arch/arm/mach-bcm/board_bcm2835.c

## Purpose
This source file primarily registers the ARM machine descriptor `BCM2835` for "BCM2835" and binds platform callbacks to matching device-tree compatibles.

## Important APIs/Data Structures
Primary routines: `DT_MACHINE_START`.
Machine-descriptor hooks: `BCM2835` / "BCM2835".

## Control Flow
Boot flow enters through the ARM machine descriptor in this file. Generic ARM startup matches compatibles and invokes the registered callbacks such as `map_io`, `init_machine`, `init_irq`, `restart`, or `smp` at the appropriate stage.

## Dependencies
Direct code dependencies: `linux/init.h`, `linux/irqchip.h`, `linux/of_address.h`, `asm/mach/arch.h`, `asm/mach/map.h`, `platsmp.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-bcm` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
It integrates with the ARM machine-registration path through the machine descriptor macro and the compatible strings embedded there.
Call-level integration surfaces include `DT_MACHINE_START` when those symbols are referenced from other files or callback tables.
Device-tree integration is explicit through OF helpers, device-node lookups, or compatible-table declarations.
Interrupt integration reaches Linux irqchip/irqdomain layers rather than standalone board code.

## Risks
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Runtime signal: most of this code executes during early boot or board bring-up, so validation usually comes from successful kernel start-up on matching hardware or DTs.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
