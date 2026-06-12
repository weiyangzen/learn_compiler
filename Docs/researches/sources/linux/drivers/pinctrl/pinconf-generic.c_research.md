# Research: sources/linux/drivers/pinctrl/pinconf-generic.c

## Purpose

`pinconf-generic.c` implements the generic pin configuration helpers used by Linux pinctrl drivers. It translates standard firmware properties into packed `PIN_CONFIG_*` values, builds pinctrl maps from device-tree nodes, and provides generic debugfs formatting for drivers that set `confops->is_generic`.

## Important APIs and Data Structures

- `conf_items[]` maps generic `enum pin_config_param` values to debug display strings, units, and optional value tables under `CONFIG_DEBUG_FS`.
- `dt_params[]` maps device-tree property names such as `bias-pull-up`, `drive-strength`, `input-debounce`, and `slew-rate` to packed pinconf parameters.
- `parse_fw_cfg()` is the core firmware parser. It reads integer or string-valued firmware properties, applies default values, packs them with `pinconf_to_config_packed()`, and detects repeated parameters.
- Exported helpers include `pinconf_generic_dump_config()`, `pinconf_generic_parse_dt_pinmux()`, `pinconf_generic_parse_dt_config()`, `pinconf_generic_dt_subnode_to_map()`, `pinconf_generic_dt_node_to_map()`, and `pinconf_generic_dt_free_map()`.

## Control Flow

Debug dumps flow through `pinconf_generic_dump_pins()`, which first checks `ops->is_generic`, then calls `pin_config_get_for_pin()` or `pin_config_group_get()` for each known generic and custom item. Device-tree parsing starts in `pinconf_generic_dt_node_to_map()`: it parses the referenced node itself, then each available child node, through `pinconf_generic_dt_subnode_to_map()`. Each subnode decides whether it targets `pins` or `groups`, optionally adds mux maps for a `function` property, and optionally adds config maps from `pinconf_generic_parse_dt_config()`.

`pinconf_generic_parse_dt_pinmux()` handles packed `pinmux` cells by splitting each u32 into pin identity bits `[31:8]` and mux bits `[7:0]`.

## Dependencies

This file depends on the pinctrl core (`core.h`), internal pinconf declarations (`pinconf.h`), `pinctrl-utils.h`, the generic pinconf public API, OF/fwnode property APIs, debugfs/seq_file when enabled, and kernel allocation helpers.

## Integration Points

Pinctrl drivers use these helpers in their `pinctrl_ops.dt_node_to_map`, `dt_free_map`, and debug callbacks. The file also integrates with driver-specific custom parameters through `pctldev->desc->custom_params` and `custom_conf_items`.

## Risks

- `parse_fw_cfg()` logs conflicting bias/drive combinations but only returns an error for exact duplicate parameters, so invalid combinations may continue into driver callbacks.
- Custom parameters skip duplicate detection when their numeric parameter exceeds the generic count.
- `pinconf_generic_parse_dt_pinmux()` uses devm allocation but explicitly frees on error, so callers must not reuse failed output pointers.
- DT map generation duplicates one shared `configs` array into map entries through helper APIs; correctness depends on `pinctrl_utils_add_map_configs()` copying ownership as expected.

## Test/Build Signals

Compile coverage is controlled by `CONFIG_GENERIC_PINCONF`, `CONFIG_OF`, and `CONFIG_DEBUG_FS`. Useful runtime signals are successful DT map creation, absence of duplicate/conflict logs during boot, and readable `pinconf-pins` / `pinconf-groups` debugfs output for generic drivers.
