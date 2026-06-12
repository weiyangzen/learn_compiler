# Research: sources/linux/include/dt-bindings/interrupt-controller/mips-gic.h

## Purpose
This header defines source-type constants for MIPS GIC interrupt specifiers.

## Important APIs/Data Structures
It exports `GIC_SHARED`, `GIC_LOCAL` to distinguish shared GIC interrupts from CPU-local GIC interrupts.

## Control Flow
There is no runtime code in this header. During device-tree preprocessing, symbolic interrupt specifier cells expand to the numeric constants in this file; at boot, the matching irqchip driver and generic IRQ domain parse those cells into Linux IRQ mappings and trigger configuration.

## Dependencies
It includes `<dt-bindings/interrupt-controller/irq.h>` for the standard trigger flag cell values.

## Integration Points
MIPS DTS files use these constants in interrupt specifiers for devices and local CPU interrupt sources attached to the MIPS GIC.

## Risks
Shared and local sources have different numbering domains. Using the wrong type can map a device IRQ to an unrelated per-CPU source.

## Test/Build Signals
Build signals are successful dtc preprocessing and `make dtbs_check` for DTS files that include this header. Runtime signals are irqchip probe success, expected `/proc/interrupts` entries, and device interrupts firing with the configured polarity or edge mode.
