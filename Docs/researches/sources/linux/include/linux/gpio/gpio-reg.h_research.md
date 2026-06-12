# Research: sources/linux/include/linux/gpio/gpio-reg.h

## Purpose
This header declares a compact register-backed GPIO controller helper for devices controlled through a single register-like storage location.

## Important APIs/Data Structures
`gpio_reg_init()` creates or initializes a `gpio_chip` from a device, MMIO register pointer, static base, line count, label, direction mask, default output value, optional line names, optional IRQ domain, and optional IRQ list. `gpio_reg_resume()` restores state for an existing chip after resume.

## Control Flow
A driver calls `gpio_reg_init()` during probe with its register address and static configuration. If suspend/resume is involved, resume handling calls `gpio_reg_resume()` to synchronize hardware state.

## Dependencies
The header uses Linux types, MMIO pointer annotations, `struct device`, `struct gpio_chip`, and optional `struct irq_domain` integration.

## Integration Points
Small platform or MFD drivers can use this API to expose register bits as GPIO lines without implementing a full custom gpiolib provider. IRQ domain arguments allow integration with interrupt mappings when available.

## Risks
The static `base` argument can conflict with modern dynamic GPIO numbering expectations. Direction and default-output bitmasks must match hardware bit layout. Resume correctness depends on saved state in the implementation.

## Test/Build Signals
Build coverage requires the gpio-reg implementation and gpiolib. Runtime signals include probe success, correct initial direction/output masks, optional IRQ mapping, and preserved/restored output state across suspend and resume.
