# Research: sources/linux/drivers/gpu/drm/pl111/pl111_versatile.c

## Purpose
This file contains board-family integration for ARM Integrator, Versatile, RealView, and Versatile Express systems using PL110/PL111 CLCD controllers. It adapts generic PL111 variant data, connector enable/disable hooks, syscon register programming, and Versatile Express mux selection to board-specific display wiring.

## Important APIs/data structures
- `enum versatile_clcd` identifies supported syscon families.
- `versatile_clcd_of_match` and `impd1_clcd_of_match` map compatible strings to board types.
- `pl111_integrator_enable()`, `pl111_impd1_enable()`, `pl111_versatile_enable()`, and `pl111_realview_clcd_enable()` program connector mux and power bits.
- `pl110_integrator`, `pl110_impd1`, `pl110_versatile`, `pl111_realview`, and `pl111_vexpress` override format lists, fb depth, and variant quirks.
- `pl111_versatile_init()` is the exported integration entry point.

## Control flow
Initialization finds a matching syscon node. Versatile Express takes a special path through `pl111_vexpress_clcd_init()`, which inspects root display nodes, decides whether the motherboard CLCD or core tile should drive DVI, creates a vexpress regmap, writes the mux value, and switches the variant. Other boards obtain a syscon regmap, select a variant and connector callbacks by board type, and return to generic probe.

## Dependencies
The file depends on OF matching, syscon/regmap, platform device lookup, Versatile config regmap support, DRM fourcc format codes, and `pl111_drm.h` variant fields.

## Integration points
`pl111_drv.c` calls `pl111_versatile_init()` before Nomadik setup and before display initialization. The selected variant feeds supported pixel formats and quirks into the rest of the PL111 display pipeline. Connector enable and disable callbacks are stored in `priv->variant` for use by display code declared outside this file.

## Risks
The file uses a global `versatile_syscon_map`, so it assumes one active syscon context at a time. Versatile Express muxing can intentionally return `-ENODEV` to deactivate the wrong CLCD instance. Several variants mark broken vblank or clock divider behavior, so common modeset paths must respect those flags. Unsupported pixel formats only log errors in the connector programming helpers.

## Test/build signals
Build signals include availability of syscon, OF, and optional `CONFIG_VEXPRESS_CONFIG`. Runtime signals are board-specific DRM info logs, successful syscon lookup, expected DVI mux logs on Versatile Express, and correct default fb depth and format exposure for the selected board family.
