# Research: sources/linux/include/dt-bindings/interrupt-controller/apple-aic.h

## Purpose
This header defines Apple AIC interrupt class and local interrupt identifiers for Apple Silicon device trees.

## Important APIs/Data Structures
It exports `AIC_IRQ`, `AIC_FIQ`, `AIC_TMR_HV_PHYS`, `AIC_TMR_HV_VIRT`, `AIC_TMR_GUEST_PHYS`, `AIC_TMR_GUEST_VIRT`, `AIC_CPU_PMU_E`, `AIC_CPU_PMU_P`. `AIC_IRQ` and `AIC_FIQ` select the top-level interrupt class; timer and PMU constants identify per-CPU local interrupt sources.

## Control Flow
There is no runtime code in this header. During device-tree preprocessing, symbolic interrupt specifier cells expand to the numeric constants in this file; at boot, the matching irqchip driver and generic IRQ domain parse those cells into Linux IRQ mappings and trigger configuration.

## Dependencies
It includes `<dt-bindings/interrupt-controller/irq.h>` so interrupt specifiers can use standard edge and level flags.

## Integration Points
Apple SoC DTS files use these constants in `interrupts` cells for AIC-backed device IRQs, FIQs, architectural timers, and CPU PMU events.

## Risks
Timer and PMU IDs are local-source selectors, not Linux IRQ numbers. Mixing class and local-source fields can produce invalid interrupt mappings.

## Test/Build Signals
Build signals are successful dtc preprocessing and `make dtbs_check` for DTS files that include this header. Runtime signals are irqchip probe success, expected `/proc/interrupts` entries, and device interrupts firing with the configured polarity or edge mode.
