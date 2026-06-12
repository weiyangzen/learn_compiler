# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce80/hw_translate_dce80.c

## Purpose
Translates between DCE 8 GPIO MMIO offsets/masks and the shared DAL GPIO identifier model.

## Important APIs/Data Structures
Exports `dal_hw_translate_dce80_init(struct hw_translate *translate)`. The implementation uses `index_from_vector`, `offset_to_id`, `id_to_offset`, and a static `hw_translate_funcs` table.

## Control Flow
The forward path decodes generic, HPD, sync, GSL, GPIO pad, DDC, VGA DDC, and I2C pad offsets. The reverse path covers DDC data/clock, generic, HPD, sync, GSL, and GPIO pad, then derives Y/EN/MASK register metadata.

## Dependencies
Uses DCE 8 display headers and SMU 7.0.1 register definitions for GPIO pad addressing.

## Integration Points
Used by the GPIO service for IRQ creation, DDC handle creation, generic mux creation, and pin-info lookup on DCE8 ASICs.

## Risks
GPIO pad conversion assumes a one-hot mask. Invalid mask/id combinations assert via `BREAK_TO_DEBUGGER` and return failure.

## Test/Build Signals
Build validates register symbol compatibility. Runtime validation should exercise both HPD and GPIO pad IRQ source decoding.
