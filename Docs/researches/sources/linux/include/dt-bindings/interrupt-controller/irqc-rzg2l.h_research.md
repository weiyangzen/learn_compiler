# Research: sources/linux/include/dt-bindings/interrupt-controller/irqc-rzg2l.h

## Purpose
This header defines Renesas RZ/G2L IRQC external interrupt identifiers for device-tree users.

## Important APIs/Data Structures
It exports `RZG2L_NMI`, `RZG2L_IRQ0`, `RZG2L_IRQ1`, `RZG2L_IRQ2`, `RZG2L_IRQ3`, `RZG2L_IRQ4`, `RZG2L_IRQ5`, `RZG2L_IRQ6`, `RZG2L_IRQ7`: one NMI source and eight numbered external IRQ inputs.

## Control Flow
There is no runtime code in this header. During device-tree preprocessing, symbolic interrupt specifier cells expand to the numeric constants in this file; at boot, the matching irqchip driver and generic IRQ domain parse those cells into Linux IRQ mappings and trigger configuration.

## Dependencies
It has no include dependencies; standard trigger flags are supplied separately by the interrupt specifier schema.

## Integration Points
RZ/G2L DTS files use these IDs in IRQC interrupt specifiers for NMI and IRQ0 through IRQ7 inputs.

## Risks
The IDs select controller inputs, not GPIO numbers. Board files must keep pinctrl routing and IRQC source selection aligned.

## Test/Build Signals
Build signals are successful dtc preprocessing and `make dtbs_check` for DTS files that include this header. Runtime signals are irqchip probe success, expected `/proc/interrupts` entries, and device interrupts firing with the configured polarity or edge mode.
