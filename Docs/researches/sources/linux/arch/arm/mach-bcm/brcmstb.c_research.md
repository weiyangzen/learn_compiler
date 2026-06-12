# Research: sources/linux/arch/arm/mach-bcm/brcmstb.c

## Purpose
This source file primarily registers the ARM machine descriptor `BRCMSTB` for "Broadcom STB (Flattened Device Tree)" and binds platform callbacks to matching device-tree compatibles.

## Important APIs/Data Structures
Primary routines: `DT_MACHINE_START`.
Machine-descriptor hooks: `BRCMSTB` / "Broadcom STB (Flattened Device Tree)".

## Control Flow
Boot flow enters through the ARM machine descriptor in this file. Generic ARM startup matches compatibles and invokes the registered callbacks such as `map_io`, `init_machine`, `init_irq`, `restart`, or `smp` at the appropriate stage.

## Dependencies
Direct code dependencies: `linux/init.h`, `linux/irqchip.h`, `asm/mach-types.h`, `asm/mach/arch.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-bcm` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
It integrates with the ARM machine-registration path through the machine descriptor macro and the compatible strings embedded there.
Call-level integration surfaces include `DT_MACHINE_START` when those symbols are referenced from other files or callback tables.
Interrupt integration reaches Linux irqchip/irqdomain layers rather than standalone board code.

## Risks
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Runtime signal: most of this code executes during early boot or board bring-up, so validation usually comes from successful kernel start-up on matching hardware or DTs.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
