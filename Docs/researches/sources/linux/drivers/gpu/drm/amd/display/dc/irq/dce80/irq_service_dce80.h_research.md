# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce80/irq_service_dce80.h

## Purpose
`irq_service_dce80.h` declares the DCE80 IRQ service factory.

## Important APIs/Data Structures
It includes `../irq_service.h` and declares `dal_irq_service_dce80_create(struct irq_service_init_data *init_data)`.

## Control Flow
ASIC initialization uses the factory to allocate and initialize a DCE80 `irq_service`.

## Dependencies
The header depends on generic IRQ service types.

## Integration Points
It is selected by the display initialization code for DCE8-generation hardware and by the IRQ Makefile object list.

## Risks
The header intentionally exposes only construction. Any behavior changes must occur in the C implementation or shared DCE110 helpers.

## Test/Build Signals
Build/link success for DCE80 configurations and successful runtime IRQ service creation are the main signals.
