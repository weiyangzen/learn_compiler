# Research: sources/linux/drivers/gpio/gpio-ws16c48.c

## Purpose

This file implements the GPIO driver for WinSystems WS16C48 ISA digital I/O boards. It exposes 48 GPIO lines backed by I/O ports and integrates the board's 24 interrupt-capable inputs through regmap-irq. Device base addresses and IRQ lines are supplied by module parameters.

## Important APIs/Data Structures

`struct ws16c48_gpio` stores the regmap, irq mask state, raw spinlock, and `gpio_regmap` handle. The file defines an I/O-port regmap configuration with readable, writable, and volatile ranges; `ws16c48_regmap_irqs` maps 24 interrupt bits; and `ws16c48_names` names all 48 lines. Important hooks are `ws16c48_handle_pre_irq`, `ws16c48_handle_post_irq`, `ws16c48_handle_mask_sync`, `ws16c48_set_type_config`, `ws16c48_irq_init_hw`, and `ws16c48_probe`.

## Control Flow

The ISA helper macro registers devices based on the `base` and `irq` module parameter arrays. Probe initializes an I/O-port regmap, allocates state, initializes hardware interrupt pages, registers a `gpio_regmap` GPIO chip for the data ports, then registers a regmap irq chip if an IRQ line is provided. Regmap-irq callbacks select the correct page, synchronize masks, and program polarity or enable bits according to requested IRQ type.

## Dependencies

The driver depends on ISA device helpers, module parameter hardware arrays, I/O-port regmap support, `gpio-regmap`, regmap-irq, raw spinlocks, and the generic max-number-of-ISA-devices helpers. It also depends on page-selection hardware via the page lock register.

## Integration Points

Consumers see a gpio-regmap-backed 48-line chip with named lines. IRQ consumers use regmap-irq child interrupts created from the supplied ISA IRQ line. Integration is parameter-driven: `base` selects board I/O regions and `irq` selects interrupt lines.

## Risks

The hardware uses paged registers sharing the same offset, so pre/post IRQ page locking is critical. Mismatched `base` and `irq` module parameter counts can leave boards without IRQ support or with unexpected mapping. Interrupt type configuration has to coordinate polarity and enable pages; incorrect mask sync can leave stale interrupts enabled. ISA resource conflicts are likely on legacy systems.

## Test/Build Signals

Build signals are `module_isa_driver_with_irq(ws16c48_driver, num_ws16c48, num_irq)`, `module_param_hw_array(base, ...)`, `module_param_hw_array(irq, ...)`, and `MODULE_DESCRIPTION("WinSystems WS16C48 GPIO driver")`. Runtime checks should cover 48-line registration, I/O-port regmap access, optional IRQ registration, page-lock transitions, mask synchronization, and supported interrupt type programming.
