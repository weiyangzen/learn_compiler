# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce60/hw_translate_dce60.c

## Purpose
Implements GPIO translation for DCE 6.0 register layouts, including older GPIO pad and SMU-related pad registers.

## Important APIs/Data Structures
Exports `dal_hw_translate_dce60_init(struct hw_translate *translate)`. Static helpers include `index_from_vector`, `offset_to_id`, and `id_to_offset`, all feeding the `hw_translate_funcs` table.

## Control Flow
`offset_to_id` maps grouped generic, HPD, sync, GSL, GPIO pad, DDC, VGA DDC, and I2C pad registers to DAL IDs/enums. `index_from_vector` turns one-hot GPIO pad masks into pad indices. `id_to_offset` reverses known IDs and fills companion register offsets and masks.

## Dependencies
Uses DCE 6 display register/mask headers plus an SMU 6 register header for GPIO pad definitions.

## Integration Points
Used by the GPIO service for DCE 6 builds to decode IRQ/DDC offsets and provide `gpio_pin_info`.

## Risks
`index_from_vector` only succeeds for one-hot masks. Unsupported or multi-bit masks assert and return `GPIO_ENUM_UNKNOWN` or false.

## Test/Build Signals
SI-enabled builds validate symbol availability. Runtime testing should include GPIO pad IRQ decoding because that path is older-generation specific.
