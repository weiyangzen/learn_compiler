# Research: sources/linux/drivers/pinctrl/spear/pinctrl-spear.c

## Purpose

This file implements the common SPEAr pinmux core. It consumes SoC-specific machine data, translates DT pinmux nodes into maps, programs regmap-backed mux registers, manages optional mode selection, supports GPIO mux handoff, and registers a pinctrl device.

## Important APIs/Data Structures

`struct spear_pmx` stores device, pinctrl device, machine data, and regmap. The common descriptor `spear_pinctrl_desc` uses `spear_pinctrl_ops` and `spear_pinmux_ops`. `muxregs_endisable` applies masked mux register updates. `set_mode` selects a SoC mode from `machdata->pmx_modes`. `pmx_init_addr` and `pmx_init_gpio_pingroup_addr` patch placeholder mux register offsets in SoC tables. `spear_pinctrl_probe` is the public probe helper for SoC-specific drivers.

## Control Flow

SoC-specific drivers call `spear_pinctrl_probe` with their `struct spear_pinctrl_machdata`. Probe obtains a regmap from the device node, optionally reads `st,pinmux-mode` and programs mode registers, stores driver data, fills pins in the shared descriptor, and registers pinctrl. DT map parsing expects child nodes with `st,function` and `st,pins`; each string in `st,pins` becomes one mux-group map. `set_mux` finds modemux entries valid for the active mode and enables their mux registers. GPIO request/free optionally toggles group mux registers and calls a SoC-specific hook.

## Dependencies

The file depends on `pinctrl-spear.h`, Linux regmap via `device_node_to_regmap`, OF, platform, pinctrl machine/core APIs, and pinmux APIs. It relies on SoC-specific machine data defined outside this listed subset.

## Integration Points

It is the common engine for unlisted SPEAr SoC pinctrl files built by the SPEAr Makefile. It also integrates with PLGPIO and GPIO users through `.gpio_request_enable` and `.gpio_disable_free`. Device tree integration uses ST-specific `st,function`, `st,pins`, and optional `st,pinmux-mode` properties.

## Risks

`spear_pinctrl_desc` is a static mutable descriptor; if multiple SPEAr controllers were registered, pins/npins assignment could be shared unexpectedly. `muxregs_endisable` disables a mux by writing `mask & ~val`, which depends on the table encoding being symmetrical. DT parsing allocates a map with raw `kzalloc_objs` and only frees through `dt_free_map`; error paths before return need careful auditing. Mode filtering can reject groups if `st,pinmux-mode` or table mode masks are wrong.

## Test/Build Signals

Build signals include successful compilation and link with SoC-specific files using `spear_pinctrl_probe`. Runtime tests should cover DT map parsing, mode selection success/failure, mux enable for active modes, unsupported group errors, GPIO request/free hooks, and regmap write values for mux enable/disable.
