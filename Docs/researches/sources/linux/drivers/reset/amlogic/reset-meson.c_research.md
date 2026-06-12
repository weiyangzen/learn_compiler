# Research: sources/linux/drivers/reset/amlogic/reset-meson.c

## Purpose
This file implements the MMIO platform driver for Amlogic Meson reset controllers. It maps hardware registers, selects the correct reset layout for a compatible, and delegates operation implementation to the Meson common code.

## Important APIs/data structures
Static `struct meson_reset_param` values describe Meson8b/GXBB/AXG, A1, S4/C3, and T7 reset layouts. The OF match table maps Amlogic compatibles to these parameter sets. `regmap_config` defines a 32-bit MMIO regmap.

## Control flow
Probe obtains match data, maps the platform MMIO resource, initializes a regmap over it, and calls `meson_reset_controller_register()`. The common code then exposes the actual reset ops and reset count.

## Dependencies
The driver depends on platform bus, OF matching, MMIO resource mapping, `REGMAP_MMIO`, and the Meson reset common module namespace.

## Integration points
Compatible strings include `amlogic,meson8b-reset`, `amlogic,meson-gxbb-reset`, `amlogic,meson-axg-reset`, `amlogic,meson-a1-reset`, `amlogic,meson-s4-reset`, `amlogic,c3-reset`, and `amlogic,t7-reset`. Consumers use the standard reset framework through this registered provider.

## Risks
Wrong compatible-to-parameter selection exposes the wrong number of reset lines or offsets. Regmap initialization failure prevents all reset consumers from probing.

## Test/build signals
Built by `CONFIG_RESET_MESON`. Probe success requires one MMIO resource and a matching OF node; module imports the `MESON_RESET` namespace.
