# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c

## Purpose
Implements GPIO translation for DCN 4.01 with a reduced set of DDC and HPD lines relative to older generations.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn401_init(struct hw_translate *tr)`. Uses the standard `hw_translate_funcs` forward/reverse mapping table.

## Control Flow
`offset_to_id` decodes generic, HPD, GSL, DDC1-4, and VGA DDC offsets; comments mark DDC5/I2C pad and other legacy blocks as absent. `id_to_offset` maps DDC data/clock only for DDC1-4, generic A-D, HPD1-5, and GSL, then derives Y/EN/MASK offsets.

## Dependencies
Uses DCN 4.1.0 offset/mask headers and locally defined DCN base segment macros.

## Integration Points
Installed for DCN4.01 translation and used by GPIO service IRQ/DDC/generic-mux and pin-info paths.

## Risks
Several older lines are commented out rather than handled, so porting changes from DCN3 translators requires careful hardware capability review.

## Test/Build Signals
Build validates DCN4.01 field names. Runtime tests should verify DDC1-4/VGA and HPD1-5 behavior and rejection of removed lines.
