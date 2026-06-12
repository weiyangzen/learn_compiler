# Research: sources/linux/include/dt-bindings/interrupt-controller/irq.h

## Purpose
This header defines the common interrupt trigger flags used by most interrupt-controller device-tree bindings.

## Important APIs/Data Structures
It exports `IRQ_TYPE_NONE`, edge flags for rising/falling/both edges, and level flags for high/low active interrupts. `IRQ_TYPE_EDGE_BOTH` is composed from the rising and falling bits, making the flag cell a small bitfield rather than a pure enum.

## Control Flow
There is no runtime code in this header. During device-tree preprocessing, symbolic interrupt specifier cells expand to the numeric constants in this file; at boot, the matching irqchip driver and generic IRQ domain parse those cells into Linux IRQ mappings and trigger configuration.

## Dependencies
It has no include dependencies and is intentionally generic so architecture- and controller-specific headers can include it.

## Integration Points
It is included by controller headers such as ARM GIC, Apple AIC, and MIPS GIC, and it is used directly in DTS interrupt specifier flag cells.

## Risks
The numeric values are a cross-binding ABI. Changing bit assignments would alter interrupt polarity or trigger mode for existing device trees.

## Test/Build Signals
Build signals are successful dtc preprocessing and `make dtbs_check` for DTS files that include this header. Runtime signals are irqchip probe success, expected `/proc/interrupts` entries, and device interrupts firing with the configured polarity or edge mode.
