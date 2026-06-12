# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_translate_dcn20.c

## Purpose
Provides DCN 2.0 GPIO translation while reusing much of the DCN 1-style register naming for GPIO blocks.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn20_init(struct hw_translate *tr)`. Core data exchange is through `enum gpio_id`, `en`, and `struct gpio_pin_info`.

## Control Flow
`offset_to_id` decodes generic, HPD, GSL, and DDC offsets; sync handling is absent compared with DCE/DCN1. `id_to_offset` supports DDC data/clock, generic A-D, HPD1-6, and limited GSL mappings, then fills derived GPIO companion offsets.

## Dependencies
Includes DCN 1.0 offset/mask headers and SOC15/Vega offsets despite being the DCN 2.0 translator, reflecting compatible GPIO register naming.

## Integration Points
Installed by the DCN2 translator selector and used by the GPIO service for DDC/IRQ/generic mux translation.

## Risks
The include/header generation mix is easy to disturb; DCN2 factory uses DCN2 headers while this translator uses DCN1 GPIO symbols.

## Test/Build Signals
Build confirms symbol compatibility. Runtime signals should focus on HPD/DDC translation and absence of sync/GSL expectations on DCN2.
