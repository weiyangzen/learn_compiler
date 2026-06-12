# Research: sources/linux/drivers/reset/amlogic/reset-meson-common.c

## Purpose
This file contains shared Amlogic Meson reset-controller logic. It implements register offset/bit translation, pulse reset, level assert/deassert, status, toggle-style resets, and a common registration helper.

## Important APIs/data structures
`struct meson_reset` stores the `reset_controller_dev`, regmap, and `meson_reset_param`. Exported symbols are `meson_reset_ops`, `meson_reset_toggle_ops`, and `meson_reset_controller_register()` in the `MESON_RESET` namespace. `struct meson_reset_param` is declared in `reset-meson.h`.

## Control flow
`meson_reset_offset_and_bit()` derives register offset and bit from a reset ID using regmap stride and configured offset. Reset operations then write or update bits through regmap. The registration helper allocates driver state, fills `reset_controller_dev`, and calls `devm_reset_controller_register()`.

## Dependencies
The file depends on regmap, the reset-controller framework, and the local Meson header. It is selected by concrete Meson drivers.

## Integration points
`reset-meson.c` and `reset-meson-aux.c` pass hardware-specific parameters into `meson_reset_controller_register()`. External module linkage uses `MODULE_IMPORT_NS("MESON_RESET")` in consumers.

## Risks
Offset and polarity fields in `meson_reset_param` must match hardware. Misconfigured `level_low_reset` inverts status and assert/deassert behavior. Regmap stride is part of ID translation, so wrong regmap config corrupts addressing.

## Test/build signals
Built by `CONFIG_RESET_MESON_COMMON`. Link success of Meson platform and auxiliary drivers validates exported symbol availability; runtime validation requires reset operations to hit expected regmap offsets.
