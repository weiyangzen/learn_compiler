# Research: sources/linux/include/dt-bindings/interrupt-controller/mvebu-icu.h

## Purpose
This header defines interrupt group identifiers for the Marvell ICU device-tree binding.

## Important APIs/Data Structures
It exports `ICU_GRP_NSR`, `ICU_GRP_SR`, `ICU_GRP_SEI`, `ICU_GRP_REI` for non-secure, secure, system-error, and RAM-error ICU interrupt groups.

## Control Flow
There is no runtime code in this header. During device-tree preprocessing, symbolic interrupt specifier cells expand to the numeric constants in this file; at boot, the matching irqchip driver and generic IRQ domain parse those cells into Linux IRQ mappings and trigger configuration.

## Dependencies
It has no include dependencies and is used as a compact group selector in ICU interrupt specifiers.

## Integration Points
Marvell Armada/MVEBU DTS files use these constants when routing ICU interrupts into the GIC or parent interrupt domain.

## Risks
The group selector affects the parent routing path and security/error domain. A wrong group can produce an interrupt that probes but never fires at the intended parent.

## Test/Build Signals
Build signals are successful dtc preprocessing and `make dtbs_check` for DTS files that include this header. Runtime signals are irqchip probe success, expected `/proc/interrupts` entries, and device interrupts firing with the configured polarity or edge mode.
