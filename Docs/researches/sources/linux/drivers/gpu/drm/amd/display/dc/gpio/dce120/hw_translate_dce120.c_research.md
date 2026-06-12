# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_translate_dce120.c

## Purpose
Implements DCE 12 GPIO translation using SOC15-style register addressing while preserving the same DAL GPIO ID model used by older DCE translators.

## Important APIs/Data Structures
Exports `dal_hw_translate_dce120_init(struct hw_translate *tr)`. Static helpers map between register offsets/masks and `enum gpio_id`, `en`, and `struct gpio_pin_info`.

## Control Flow
Address macros calculate register offsets from SOC15 base segments. `offset_to_id` recognizes generic, HPD, sync, GSL, DDC, and I2C pad registers. `id_to_offset` reverses DDC data/clock, generic, HPD, sync, and GSL IDs, then derives companion Y/EN/MASK offsets and masks.

## Dependencies
Uses DCE 12 offset/mask headers plus SOC15 and Vega IP offsets.

## Integration Points
Installed into `hw_translate` and used by GPIO service creation paths for IRQ, DDC, generic mux, and pin-info lookup.

## Risks
The translator depends on exact register-generation macros; mismatched base-index headers will silently point GPIO operations at wrong MMIO offsets if it still compiles.

## Test/Build Signals
Build confirms DCE 12 register symbols. Runtime validation should cover HPD interrupts, DDC line creation, and generic/sync/GSL pin-info translation.
