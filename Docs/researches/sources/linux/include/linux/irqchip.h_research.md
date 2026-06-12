# Research: sources/linux/include/linux/irqchip.h

## Purpose
This header provides discovery and registration macros for IRQ chip drivers using Device Tree, ACPI MADT subtables, and platform drivers.

## Important APIs and Data Structures
Important pieces include `platform_irq_probe_t`, `IRQCHIP_DECLARE()`, `platform_irqchip_probe()`, `IRQCHIP_PLATFORM_DRIVER_BEGIN()`, `IRQCHIP_MATCH()`, `IRQCHIP_PLATFORM_DRIVER_END()`, `IRQCHIP_ACPI_DECLARE()`, and `irqchip_init()`. The typecheck helpers validate callback signatures at compile time.

## Control Flow
IRQ chip drivers declare compatible-string or ACPI-subtable associations. Early boot or platform probing calls the registered initialization/probe functions. When `CONFIG_IRQCHIP` is disabled, `irqchip_init()` becomes a no-op.

## Dependencies
The header depends on ACPI, modules, OF, OF IRQ parsing, and platform device infrastructure.

## Integration Points
It integrates irqchip drivers with firmware discovery, built-in platform drivers, module device tables, and the boot-time interrupt-controller initialization path.

## Risks
Incorrect callback signatures are caught by type checking, but wrong compatible strings or ACPI subtables silently prevent probing. Platform drivers suppress bind attributes, so manual bind workflows are not expected.

## Test/Build Signals
Builds should cover Device Tree and ACPI irqchip declarations. Runtime signals include early `irqchip_init()` success, platform probe matching, and successful interrupt domain registration by discovered controllers.
