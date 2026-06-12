# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_translate_dcn10.c

## Purpose
Implements GPIO register translation for DCN 1.0 using SOC15 base-index register addressing.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn10_init(struct hw_translate *tr)`. Its static `hw_translate_funcs` table exposes `offset_to_id` and `id_to_offset`.

## Control Flow
Register macros normalize SOC15 offsets. `offset_to_id` decodes generic, HPD, sync, GSL, DDC, VGA DDC, and I2C pad offsets. `id_to_offset` reverses DDC, generic, HPD, sync, and GSL IDs and fills companion offset/mask fields in `gpio_pin_info`.

## Dependencies
Depends on DCN 1.0 offset/mask headers and Vega SOC15 base offsets.

## Integration Points
Used by `gpio_service.c` to translate hardware interrupt/DDC offsets into DAL GPIO handles and to answer pin-info queries.

## Risks
Like related translators, DDC forward translation only returns the DDC line enum and relies on higher-level DDC creation to select data versus clock IDs.

## Test/Build Signals
Build confirms DCN 1.0 macro compatibility. Runtime tests should include HPD IRQ creation and DDC line mapping for all supported DDC lines.
