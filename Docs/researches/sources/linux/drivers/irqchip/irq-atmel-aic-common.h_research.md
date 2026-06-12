# Research: sources/linux/drivers/irqchip/irq-atmel-aic-common.h

## Purpose
`irq-atmel-aic-common.h` declares the shared AIC helper interface used by the AT91 AIC and AIC5 drivers. It is the small contract that lets the front-end controller files share trigger, priority, translation, initialization, and peripheral fixup code.

## Important APIs/Data Structures
- `aic_common_set_type()` edits an SMR-style mode value after validating the requested Linux IRQ type.
- `aic_common_set_priority()` encodes AIC priority into the same register value.
- `aic_common_irq_domain_xlate()` parses Atmel three-cell interrupt specifiers.
- `aic_common_of_init()` maps registers and allocates a generic-chip irq domain.
- `aic_common_rtc_irq_fixup()` and `aic_common_rtt_irq_fixup()` clear known problematic peripheral interrupt enables.

## Control Flow
The header is included by the two front-end C files. During init they call `aic_common_of_init()`, then fill controller-specific chip callbacks and hardware initialization. During DT translation and `irq_set_type()`, they call the common xlate, priority, and trigger helpers.

## Dependencies
The declarations rely on Linux IRQ domain, OF node, irq data, and init annotations supplied by included kernel headers in the including C files.

## Integration Points
The header forms the private irqchip-internal interface between `irq-atmel-aic-common.c`, `irq-atmel-aic.c`, and `irq-atmel-aic5.c`.

## Risks
The header has no include guards for dependent type declarations beyond its own guard, so include order depends on callers including IRQ/OF headers. API changes here affect both Atmel controller implementations.

## Test/Build Signals
Build signals are type-correct callers in both front-end drivers. Runtime validation is indirect: successful AIC/AIC5 probing, DT translation, trigger programming, and fixup execution.
