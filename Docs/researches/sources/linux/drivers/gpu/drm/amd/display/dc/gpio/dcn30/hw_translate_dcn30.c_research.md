# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn30/hw_translate_dcn30.c

## Purpose
Implements DCN 3.0 GPIO translation for Sienna Cichlid register bases.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn30_init(struct hw_translate *tr)`. Static translation helpers fill `enum gpio_id`, line enum, and `struct gpio_pin_info` records.

## Control Flow
`offset_to_id` recognizes generic, HPD, GSL, DDC1-6, and VGA DDC offsets. Comments mark missing I2C pad, power-sequence, sync, and debug registers. `id_to_offset` reverses DDC, generic, HPD, and GSL IDs and computes companion Y/EN/MASK offsets.

## Dependencies
Depends on Sienna Cichlid IP offsets, DCN 3.0 headers, and DPCS/NBIO/MMHUB headers.

## Integration Points
Used by GPIO service paths for IRQ/DDC/generic mux creation and pin-info lookup on DCN3 devices.

## Risks
Factory pin counts set GSL to zero while the translator still contains GSL mappings; normal open paths may reject translated GSL pins due to missing busyness storage.

## Test/Build Signals
Build validates register symbols. Runtime tests should cover HPD/DDC translation and ensure unsupported offsets fail predictably.
