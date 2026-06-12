# Research: sources/linux/include/dt-bindings/interrupt-controller/arm-gic.h

## Purpose
This header supplies device-tree constants for ARM Generic Interrupt Controller interrupt specifiers.

## Important APIs/Data Structures
It defines interrupt type cell values `GIC_SPI`, `GIC_PPI`, `GIC_ESPI`, `GIC_EPPI` and CPU target-mask helpers `GIC_CPU_MASK_RAW(x)` and `GIC_CPU_MASK_SIMPLE(num)`. The included common IRQ flags remain valid in the flags cell.

## Control Flow
There is no runtime code in this header. During device-tree preprocessing, symbolic interrupt specifier cells expand to the numeric constants in this file; at boot, the matching irqchip driver and generic IRQ domain parse those cells into Linux IRQ mappings and trigger configuration.

## Dependencies
It includes `<dt-bindings/interrupt-controller/irq.h>` for standard trigger and polarity flag definitions.

## Integration Points
It is consumed by ARM/ARM64 DTS files that describe GIC SPI, PPI, ESPI, or EPPI interrupts and by bindings that document GIC interrupt specifier cells.

## Risks
CPU mask helpers encode affinity bits in the historical flags cell; incorrect masks can route PPIs to the wrong CPUs or conflict with generic IRQ trigger bits.

## Test/Build Signals
Build signals are successful dtc preprocessing and `make dtbs_check` for DTS files that include this header. Runtime signals are irqchip probe success, expected `/proc/interrupts` entries, and device interrupts firing with the configured polarity or edge mode.
