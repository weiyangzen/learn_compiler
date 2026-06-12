# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce60/irq_service_dce60.h

## Purpose
`irq_service_dce60.h` exposes DCE60 IRQ translation and factory functions.

## Important APIs/Data Structures
It includes `../irq_service.h` and declares `to_dal_irq_source_dce60` plus `dal_irq_service_dce60_create`.

## Control Flow
Generic or ASIC initialization code calls the factory to create a DCE60 IRQ service. Interrupt dispatch can use the translator to map hardware `src_id` and `ext_id` to `dc_irq_source`.

## Dependencies
The header depends on generic IRQ service and `dc_irq_source` definitions.

## Integration Points
It is used by DCE60/SI display initialization and by any code that needs the DCE60 translator symbol.

## Risks
The translator is specific to DCE60 source ids; reusing it for newer hardware would misclassify interrupts.

## Test/Build Signals
Compile/link success under SI-enabled builds and correct runtime IRQ dispatch on DCE60 are the main signals.
