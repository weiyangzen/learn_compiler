# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c

## Purpose
Implements the DCN 4.2 GPIO translator, narrowed to HPD interrupt status offsets and DDC line offsets.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn42_init(struct hw_translate *tr)`. The function table provides `offset_to_id` and `id_to_offset`.

## Control Flow
`offset_to_id` ignores the mask parameter and maps HPD0-4 interrupt-status registers to HPD1-5, plus DDC1-5 and VGA DDC offsets to DDC line enums. `id_to_offset` supports only DDC data and DDC clock line lookup; generic, sync, and VIP are rejected.

## Dependencies
Uses DCN 4.2.0 and DPCS 4.0.0 register headers plus DCN base macros.

## Integration Points
Used by GPIO service DDC/IRQ creation and pin-info calls for DCN4.2. Generic factory support exists, but this translator does not provide generic offset reverse mapping.

## Risks
Mask is ignored for HPD decode, so offset identity must be sufficient. Generic mux creation by offset will fail because generic offsets are not decoded here.

## Test/Build Signals
Build validates DCN4.2 register macros. Runtime tests should verify HPD IRQ creation and DDC1-5/VGA DDC handling, plus expected failure for unsupported generic/sync paths.
