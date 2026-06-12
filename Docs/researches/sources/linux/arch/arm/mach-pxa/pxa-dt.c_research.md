# Research: sources/linux/arch/arm/mach-pxa/pxa-dt.c

## Purpose
- Device-tree machine-descriptor glue for PXA25x, PXA27x, and PXA3xx. It binds compatible strings to the correct `map_io` and restart hooks.

## Important APIs/Data Structures
- The file is mostly declarative; the important surface is its macro set and the exported declarations that other machine files compile against.

## Control Flow
- The file terminates in a machine descriptor that binds `map_io`, `init_irq`, timer, machine-init, or restart callbacks into the ARM boot sequence.
- Build-time/boot-time handoff points present here include legacy machine descriptor, DT machine descriptor.

## Dependencies
- Local dependencies visible in this file are `generic.h`.
- External dependencies are mostly Linux core headers for `asm/mach/arch.h`, `generic.h`.

## Integration Points
- It integrates at the board-description boundary by publishing a `MACHINE_START` block for non-DT boots.
- It integrates with ARM DT boot by mapping compatible strings to a machine descriptor.

## Risks
- The main risk is maintenance drift in old machine code that depends on compile-time constants more than runtime discovery.

## Test/Build Signals
- Observable build/boot signal comes from the early hook points in this file: legacy machine descriptor, DT machine descriptor.
- A practical runtime signal is successful boot far enough for the machine descriptor to hand control to timer, IRQ, and device init callbacks.
