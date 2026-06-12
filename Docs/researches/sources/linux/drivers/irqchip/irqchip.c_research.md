# Research: sources/linux/drivers/irqchip/irqchip.c

## Purpose
This file provides common irqchip initialization glue. It invokes OF irqchip discovery, ACPI irqchip probing, and supplies a shared platform-driver probe helper for irqchips registered through platform match macros.

## Important APIs/Data Structures
`irqchip_of_match_end` is a linker-section sentinel for the irqchip OF table. `__irqchip_of_table` is the linker-provided table populated by `IRQCHIP_DECLARE` users. `irqchip_init()` is the top-level init entry. `platform_irqchip_probe()` is exported for platform irqchip drivers.

## Control Flow
`irqchip_init()` calls `of_irq_init(__irqchip_of_table)` and then `acpi_probe_device_table(irqchip)`. `platform_irqchip_probe()` obtains the platform device's OF node, finds its interrupt parent, fetches the match-data probe callback, defers probing if a parent interrupt controller exists but no parent domain is registered, and finally calls the irqchip-specific probe.

## Dependencies
The file depends on OF IRQ initialization, ACPI device table probing, platform devices, irqdomain lookup, and match-data callbacks provided by irqchip platform macros.

## Integration Points
This is central glue for all irqchip drivers using linker-table declaration or platform irqchip probe helpers. It exports `platform_irqchip_probe()` under GPL for use by other irqchip code.

## Risks
Probe deferral relies on parent domain registration; incorrect firmware parent relationships can defer indefinitely or call a child before the actual needed domain exists. Missing match data returns `-EINVAL`.

## Test/Build Signals
Build signal is the linker-section sentinel and exported symbol. Runtime validation is visible through successful OF/ACPI irqchip enumeration and correct platform child deferral until parent domains exist.
