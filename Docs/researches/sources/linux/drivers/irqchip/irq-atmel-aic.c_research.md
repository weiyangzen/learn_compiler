# Research: sources/linux/drivers/irqchip/irq-atmel-aic.c

## Purpose
`irq-atmel-aic.c` implements the original 32-line Atmel AT91 Advanced Interrupt Controller. It provides the top-level ARM IRQ entry handler, DT translation with priority programming, chip callbacks, suspend/resume handling, and SoC-specific peripheral fixup selection.

## Important APIs/Data Structures
- `aic_domain` stores the singleton irq domain.
- `aic_handle()` reads IVR/ISR and dispatches the active interrupt.
- `aic_set_type()` delegates trigger encoding to common AIC code.
- `aic_irq_domain_xlate()` parses DT specifiers and programs priority bits.
- `aic_hw_init()` resets EOI, spurious vector, debug control, masks, clears, and source vectors.

## Control Flow
`aic_of_init()` rejects duplicate initialization, calls `aic_common_of_init()` for a 32-line domain, fills generic-chip registers and callbacks, initializes hardware, and installs `set_handle_irq(aic_handle)`. At interrupt entry, `aic_handle()` reads the vector and status; a zero status writes EOI for a spurious interrupt, otherwise it dispatches the vector through the domain.

## Dependencies
The driver depends on ARM exception IRQ entry, generic irq chips, OF irqchip declaration, MMIO register access, and the Atmel common helper file.

## Integration Points
Compatible string `atmel,at91rm9200-aic` selects this driver. Machine-compatible fixup table entries invoke RTC and RTT cleanup for affected AT91 SoCs.

## Risks
The singleton domain prevents multiple AIC instances. Priority programming happens during xlate, so malformed or repeated specifiers can rewrite SMR state. PM code relies on generic-chip wake and mask caches.

## Test/Build Signals
Build with AT91 ARM irqchip support. Runtime signals include a registered root handler, correct three-cell DT parsing, no AIC lockout after the eight initial EOI writes, and working suspend/resume wake masks.
