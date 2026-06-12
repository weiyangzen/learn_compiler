# Research: sources/linux/arch/arm/mach-footbridge/ebsa285.c

## Purpose
This source file primarily registers the ARM machine descriptor `EBSA285` for "EBSA285" and binds platform callbacks to matching device-tree compatibles.

## Important APIs/Data Structures
Primary routines: `ebsa285_led_get`, `ebsa285_leds_init`, `MACHINE_START`.
Named data structures: `ebsa285_led`, `led_classdev`, `led_brightness`.
Notable constants/macros: `XBUS_AMBER_L`, `XBUS_GREEN_L`, `XBUS_RED_L`, `XBUS_TOGGLE`.
Machine-descriptor hooks: `EBSA285` / "EBSA285".

## Control Flow
Boot flow enters through the ARM machine descriptor in this file. Generic ARM startup matches compatibles and invokes the registered callbacks such as `map_io`, `init_machine`, `init_irq`, `restart`, or `smp` at the appropriate stage.

## Dependencies
Direct code dependencies: `linux/init.h`, `linux/io.h`, `linux/spinlock.h`, `linux/slab.h`, `linux/leds.h`, `asm/hardware/dec21285.h`, `asm/mach-types.h`, `asm/mach/arch.h`, `common.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-footbridge` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
It integrates with the ARM machine-registration path through the machine descriptor macro and the compatible strings embedded there.
Call-level integration surfaces include `ebsa285_led_get`, `ebsa285_leds_init`, `MACHINE_START` when those symbols are referenced from other files or callback tables.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Runtime signal: most of this code executes during early boot or board bring-up, so validation usually comes from successful kernel start-up on matching hardware or DTs.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
