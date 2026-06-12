# Research: sources/linux/drivers/pinctrl/pinctrl-utils.c

## Purpose
This file provides small exported helper routines for pin controller drivers that need to construct and release `struct pinctrl_map` arrays and packed pin configuration arrays, especially while parsing Device Tree configuration nodes.

## Important APIs and Data Structures
The exported APIs are `pinctrl_utils_reserve_map()`, `pinctrl_utils_add_map_mux()`, `pinctrl_utils_add_map_configs()`, `pinctrl_utils_add_config()`, and `pinctrl_utils_free_map()`. They operate on `struct pinctrl_map`, map counters, reserved capacity counters, `enum pinctrl_map_type`, and `unsigned long` generic pinconf configuration words.

## Control Flow
Callers reserve capacity with `pinctrl_utils_reserve_map()`, append mux entries with `pinctrl_utils_add_map_mux()`, append pin or group config entries with `pinctrl_utils_add_map_configs()`, and optionally accumulate individual packed configs with `pinctrl_utils_add_config()`. Cleanup walks each map entry, frees duplicated config arrays for config map types, and then frees the map array itself.

## Dependencies
The code depends on Linux memory helpers such as `krealloc_array()`, `kmemdup_array()`, `krealloc()`, and `kfree()`, pinctrl machine-map definitions, and `pctldev->dev` for allocation error reporting. It is exported with `EXPORT_SYMBOL_GPL` for GPL pinctrl drivers.

## Integration Points
Drivers assign `pinctrl_utils_free_map()` as `dt_free_map` when using generic DT parsing helpers. SoC drivers call the reserve/add helpers when custom DT parsing needs to translate nodes into mux and pinconf maps.

## Risks
The helpers assume callers maintain correct `reserved_maps` and `num_maps` accounting. `pinctrl_utils_add_map_configs()` duplicates only the config words, not the group name string, so group or pin names must remain valid for the map lifetime. Passing an invalid config map type will not be caught here and may later confuse consumers.

## Test and Build Signals
Compile-time signals are symbol export resolution and users building against `pinctrl-utils.h`. Runtime validation comes from DT pinctrl map parsing that allocates mux/config maps, then frees them without leaks, double frees, or map-capacity warnings.
