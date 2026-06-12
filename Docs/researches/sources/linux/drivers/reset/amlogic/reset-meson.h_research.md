# Research: sources/linux/drivers/reset/amlogic/reset-meson.h

## Purpose
This header defines the shared interface between Amlogic Meson reset front-end drivers and the common Meson reset implementation.

## Important APIs/data structures
`struct meson_reset_param` carries the reset ops pointer, reset count, reset register offset, level register offset, and reset-level polarity flag. The header declares `meson_reset_controller_register()`, `meson_reset_ops`, and `meson_reset_toggle_ops`.

## Control flow
There is no runtime control flow in the header. It defines the parameter contract consumed by platform and auxiliary drivers and implemented by `reset-meson-common.c`.

## Dependencies
It includes module, regmap, and reset-controller kernel headers because the declarations expose `struct device`, `struct regmap`, and `struct reset_control_ops`.

## Integration points
`reset-meson.c` and `reset-meson-aux.c` include this header to register Meson reset controllers. `reset-meson-common.c` includes it to define the declared API.

## Risks
The parameter structure is compact but hardware-sensitive. Adding new fields requires updating all static parameter initializers. Namespace users must also import `MESON_RESET` in module code.

## Test/build signals
Build success across all Meson reset objects validates the header contract. There are no standalone tests for this header.
