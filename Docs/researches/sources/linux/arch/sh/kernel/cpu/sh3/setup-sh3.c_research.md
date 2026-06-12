# Research: sources/linux/arch/sh/kernel/cpu/sh3/setup-sh3.c

## Purpose
This file provides the common SH-3 external IRQ controller setup for the base family, covering IRQ0-IRQ5 registration plus selectable pin-sense configuration.

## Important APIs/data structures
- `vectors_irq0123` and `vectors_irq45`: vector tables for IRQ0-3 and IRQ4-5.
- `prio_registers`, `ack_registers`, and `sense_registers`: interrupt-controller register descriptions.
- `intc_desc_irq0123` and `intc_desc_irq45`: descriptors created with `DECLARE_INTC_DESC`.
- `plat_irq_setup_pins(int mode)` and `plat_irq_setup_sh3()`: exported initialization helpers.

## Control flow
- Static tables define the external IRQ vectors and how priority, acknowledge, and sense registers are programmed.
- `plat_irq_setup_pins(mode)` optionally sets IRLM mode by toggling `INTC_ICR_IRLM` when requested, then registers the IRQ0-3 controller descriptor.
- `plat_irq_setup_sh3()` registers the IRQ4-5 descriptor unconditionally.
- Higher-level setup code calls one or both helpers during architecture IRQ initialization.

## Dependencies
- SH interrupt-controller framework and `INTC_ICR` register definitions.
- Architecture code that chooses the pin mode and invokes these helpers.
- Shared use across multiple SH-3 subtype setup files.

## Integration points
- Subtype setup files call into this common code rather than duplicating IRQ4/5 handling.
- External interrupt delivery for classic SH-3 systems depends on these descriptors being installed.
- Pin-mode selection affects how board wiring maps onto the IRQ hardware.

## Risks
- The mode-dependent IRLM write can fundamentally change IRQ routing semantics.
- Split registration across two helpers means callers must invoke the right one for full coverage.
- Static tables support only the common SH-3 external IRQ shape; unusual variants need separate handling.

## Test/build signals
- Build signal is correct integration with the INTC helper macros.
- Runtime validation is working external IRQ0-IRQ5 delivery and configurable sense behavior.
- Board-specific interrupt failures may indicate the wrong mode passed into `plat_irq_setup_pins()`.

