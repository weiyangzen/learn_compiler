# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_irq.h

## Purpose
This header establishes the top-level BCM63xx IRQ numbering bases for internal and external interrupts.

## Important APIs/Data Structures
The interface is purely macro-based: `IRQ_INTERNAL_BASE`, `IRQ_EXTERNAL_BASE`, and the four external IRQ aliases `IRQ_EXT_0` through `IRQ_EXT_3`.

## Control Flow
Other BCM63xx headers and implementation files use these bases to construct CPU-specific IRQ numbers. In particular, `bcm63xx_cpu.h` builds large per-SoC IRQ tables from `IRQ_INTERNAL_BASE`.

## Dependencies
It includes `bcm63xx_cpu.h`, though the direction of conceptual dependency is the reverse: this header provides the base constants consumed by the CPU-specific IRQ definitions.

## Integration Points
It integrates the generic Linux IRQ namespace with BCM63xx-specific logical IRQ roles and external interrupt routing.

## Risks
The numbering scheme is simple, but changes here would ripple into all BCM63xx IRQ tables. The header also exposes only four external aliases even though some CPUs define additional external interrupt lines elsewhere.

## Test/Build Signals
Compile-time signals are minimal. Runtime validation is correct mapping of internal and external interrupt sources to the Linux IRQ numbers expected by the platform code.
