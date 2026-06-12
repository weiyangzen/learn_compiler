# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.c

## Purpose
Implements GPIO offset/mask translation for DCN 3.1.5.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn315_init(struct hw_translate *tr)`. Uses static forward and reverse translation helpers bound through `hw_translate_funcs`.

## Control Flow
Forward translation covers generic, HPD, GSL, DDC, and VGA DDC offsets while comments mark unsupported I2C pad and sync-style registers. Reverse translation maps DDC data/clock, generic, HPD, and GSL IDs, then fills Y/EN/MASK register fields.

## Dependencies
Uses DCN 3.1.5 offset/mask headers and locally compatible DCN base macros.

## Integration Points
Consumed through `gpio_service.c` for DCN3.15 IRQ, DDC, generic mux, and pin-info operations.

## Risks
GSL mappings exist despite zero GSL pin count in the paired factory, so service open paths may reject such handles.

## Test/Build Signals
Build validates register definitions. Runtime coverage should verify DDC1-6/VGA and HPD1-6 mapping on DCN3.15.
