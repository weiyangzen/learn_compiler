# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce110/irq_service_dce110.h

## Purpose
`irq_service_dce110.h` exposes the DCE110 IRQ service factory and shared helper functions used by nearby DCE generations.

## Important APIs/Data Structures
The header includes `../irq_service.h` and declares `dal_irq_service_dce110_create`, `to_dal_irq_source_dce110`, `dal_irq_service_dummy_set`, `dal_irq_service_dummy_ack`, and `dce110_vblank_set`.

## Control Flow
Other IRQ service implementations include this header to reuse the DCE110 source-id translator, dummy callbacks, and vblank setup callback. DCE110 construction itself is invoked through the factory.

## Dependencies
It depends on the generic IRQ service definitions, `irq_service_init_data`, `irq_source_info`, and `dc_irq_source`.

## Integration Points
DCE80 and DCE120 reuse DCE110 translation and dummy/vblank helpers. DCE60 reuses the dummy and vblank helper while providing its own translator.

## Risks
Changing helper prototypes affects multiple generation-specific IRQ services. Since helpers are shared across hardware generations, behavior changes can have broader impact than DCE110 alone.

## Test/Build Signals
Build signals include all DCE IRQ services compiling against these prototypes. Runtime signals include shared vblank behavior and dummy IRQ logging across DCE60/80/110/120.
