# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.h

## Purpose
`irq_service_dce120.h` declares the DCE120 IRQ service factory.

## Important APIs/Data Structures
It includes `../irq_service.h` and declares `dal_irq_service_dce120_create(struct irq_service_init_data *init_data)`.

## Control Flow
Callers create a DCE120 IRQ service through the factory, which returns an initialized generic `irq_service` configured by the C file.

## Dependencies
The header depends on generic IRQ service definitions and initialization data.

## Integration Points
ASIC initialization/resource construction code includes this header when selecting the DCE120 IRQ implementation.

## Risks
The header is intentionally narrow; adding shared helpers here would create cross-generation coupling. Factory callers must pass valid init data with context.

## Test/Build Signals
Build/link success for DCE120 configurations and successful IRQ service allocation at runtime are the main signals.
