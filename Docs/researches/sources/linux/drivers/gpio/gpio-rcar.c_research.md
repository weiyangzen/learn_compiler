# Research: sources/linux/drivers/gpio/gpio-rcar.c

## Purpose
`gpio-rcar.c` implements the Renesas R-Car GPIO controller as a platform GPIO and interrupt controller. It supports multiple R-Car generations whose register features differ, including output-data selection, both-edge interrupt triggering, always-valid input reads, and Gen4 input enable handling.

## Important APIs/data structures
The central state is `struct gpio_rcar_priv`, which stores the MMIO base, raw spinlock, `gpio_chip`, parent IRQ, runtime-PM wake tracking, generation feature flags, and suspend bank state. `struct gpio_rcar_info` describes generation capabilities selected through the OF match table. `struct gpio_rcar_bank_info` caches register values across suspend. The GPIO callbacks cover request/free, direction, get/set, and multiple-bit get/set. The IRQ side is represented by immutable `gpio_rcar_irq_chip` with mask, unmask, set_type, and set_wake callbacks.

## Control flow
Probe allocates private state, parses DT match data and `gpio-ranges` pin count, enables runtime PM, maps registers, initializes `gpio_chip`, registers the gpiochip, binds the IRQ domain to the PM device, and requests the shared parent IRQ. GPIO request turns on runtime PM and delegates pin ownership to pinctrl; free releases pinctrl, forces the line back to input, and drops runtime PM. Direction setup follows the hardware sequence through POSNEG, IOINTSEL, INOUTSEL, and optionally OUTDTSEL. The IRQ handler loops while pending bits are present in `INTDT & INTMSK`, clears each bit, and dispatches through the gpio IRQ domain.

## Dependencies
The driver depends on platform resources, OF match data, MMIO helpers, gpiolib, irqdomain dispatch through gpiolib, pinctrl GPIO request/free, runtime PM, and raw spinlocks. Power-management callbacks use `DEFINE_SIMPLE_DEV_PM_OPS`.

## Integration points
Device-tree compatibles include generic and generation-specific Renesas R-Car strings. The driver exposes a dynamically numbered GPIO controller and a child IRQ domain, while handling the parent IRQ itself with `devm_request_irq()`. Pinctrl integration is required for line ownership. Suspend/resume restore both GPIO and interrupt configuration.

## Risks
Generation flags must match hardware; incorrect `has_always_in`, `has_both_edge_trigger`, or `has_inen` values change register access and interrupt behavior. The interrupt mask registers have write-one style semantics, so wrong writes can lose or expose IRQs. Runtime PM reference handling in request/free must remain balanced. Resume replay depends on valid-line filtering and cached register state.

## Test/build signals
Build coverage comes from compiling the platform driver with R-Car GPIO support and OF enabled. Runtime signals include `dev_info()` reporting the number of GPIOs, successful parent IRQ request, GPIO line direction/read/write tests, IRQ type tests for level and edge modes, both-edge rejection on Gen1, runtime PM request/free balancing, and suspend/resume restoration.
