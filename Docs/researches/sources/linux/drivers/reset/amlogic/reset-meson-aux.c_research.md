# Research: sources/linux/drivers/reset/amlogic/reset-meson-aux.c

## Purpose
This file provides an auxiliary-bus Meson reset driver for reset blocks exposed by a parent device that already owns the register map, especially audio-related Meson blocks.

## Important APIs/data structures
The file defines several `struct meson_reset_param` instances for A1 audio, A1 audio VAD, G12A audio, and SM1 audio reset layouts. The auxiliary ID table maps names such as `meson-clkc-reset.a1-audio` to those parameter sets.

## Control flow
The auxiliary probe obtains the parent regmap with `dev_get_regmap()`, retrieves the selected `meson_reset_param` from the auxiliary ID entry, and calls `meson_reset_controller_register()` to register a reset controller.

## Dependencies
It depends on `AUXILIARY_BUS`, regmap, and the exported Meson reset common module namespace. The parent device must expose a usable regmap.

## Integration points
The driver integrates with parent clock or multifunction devices that instantiate matching auxiliary devices. It imports the `MESON_RESET` namespace for `meson_reset_controller_register()` and Meson reset ops.

## Risks
Probe fails with `-ENODEV` if the parent has no regmap. The reset count and offsets are hard-coded per auxiliary ID, so a wrong ID-to-parameter mapping can expose invalid reset lines.

## Test/build signals
Built by `CONFIG_RESET_MESON_AUX`. Successful auxiliary matching and reset-controller registration are the key runtime signals.
