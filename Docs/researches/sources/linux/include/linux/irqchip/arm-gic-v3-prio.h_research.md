# Research: sources/linux/include/linux/irqchip/arm-gic-v3-prio.h

## Purpose
This header defines ARM GICv3 priority values and conversions used for IRQ and NMI priority handling.

## Important APIs and Data Structures
Important macros include `GICV3_PRIO_UNMASKED`, `GICV3_PRIO_IRQ`, `GICV3_PRIO_NMI`, `GICV3_PRIO_PSR_I_SET`, `__gicv3_prio_to_ns()`, `__gicv3_ns_to_prio()`, and `__gicv3_prio_valid_ns()`.

## Control Flow
GICv3 CPU-interface code uses these constants to program priority masks and translate between architectural priority values and the non-secure representation.

## Dependencies
The header is macro-only and relies on fixed GICv3 priority encoding assumptions.

## Integration Points
It integrates with GICv3 irqchip code, NMI support, and CPU-interface priority masking.

## Risks
Incorrect priority constants can make IRQs unmaskable, mask NMIs accidentally, or invert interrupt preemption behavior.

## Test/Build Signals
Tests should cover IRQ/NMI delivery at expected priority masks and validate non-secure conversion macros for valid priority values.
