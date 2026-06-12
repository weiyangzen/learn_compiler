# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn10/irq_service_dcn10.h

## Purpose
`irq_service_dcn10.h` declares the DCN10 IRQ service factory.

## Important APIs/Data Structures
It includes `../irq_service.h` and declares `dal_irq_service_dcn10_create(struct irq_service_init_data *init_data)`.

## Control Flow
ASIC initialization calls the factory to allocate and configure a DCN10 IRQ service using the C file's DCN-specific source table and translator.

## Dependencies
The header depends on generic IRQ service types and initialization data.

## Integration Points
It is selected for DCN1-generation display hardware and linked through the IRQ Makefile.

## Risks
This header only declares construction; using it on non-DCN10 hardware would install the wrong source table and translator.

## Test/Build Signals
Build/link success for DCN10 configurations and working runtime interrupt dispatch are the primary signals.
