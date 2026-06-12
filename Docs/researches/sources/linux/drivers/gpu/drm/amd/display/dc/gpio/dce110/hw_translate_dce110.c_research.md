# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_translate_dce110.c

## Purpose
Provides the DCE 11.0 GPIO translator: it maps register offsets and bit masks to DAL GPIO IDs/enumerations, and maps DAL IDs back to register offsets for pin-info queries.

## Important APIs/Data Structures
The exported API is `dal_hw_translate_dce110_init(struct hw_translate *tr)`, which installs a static `hw_translate_funcs` table with `offset_to_id` and `id_to_offset`. The main data object consumed is `struct gpio_pin_info`.

## Control Flow
`offset_to_id` switches on DCE register offsets for generic, HPD, sync, GSL, DDC, and I2C pad blocks, then switches on masks for grouped GPIO registers. `id_to_offset` performs the reverse and fills derived Y/EN/MASK offsets as `offset + 2`, `offset + 1`, and `offset - 1`.

## Dependencies
Uses `dm_services.h`, GPIO type definitions, the generic `hw_translate` interface, and DCE 11.0 register/mask headers.

## Integration Points
`gpio_service.c` calls this translator through `service->translate.funcs` when creating IRQs, DDC handles, generic muxes, and pin-info responses.

## Risks
Unsupported masks assert and return false. DDC offset-to-ID intentionally leaves `id` unset because DDC creation later chooses data/clock IDs, so callers must follow that convention.

## Test/Build Signals
Compile coverage depends on DCE 11 register symbols and the `hw_translate_funcs` layout. Runtime signals are successful HPD/DDC creation and valid `dal_gpio_get_pin_info` results for DCE 11 ASICs.
