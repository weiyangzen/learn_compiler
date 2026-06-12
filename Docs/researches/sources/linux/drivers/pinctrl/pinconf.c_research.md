# Research: sources/linux/drivers/pinctrl/pinconf.c

## Purpose

`pinconf.c` is the internal core for applying pin configuration maps. It validates map entries, translates map names into pin or group selectors, dispatches configuration operations to controller drivers, exposes direct get/set helpers, and installs debugfs views for pin and group configuration.

## Important APIs and Data Structures

- `pinconf_check_ops()` enforces that a pinconf-capable controller can set either per-pin or per-group configuration.
- `pinconf_validate_map()` validates `PIN_MAP_TYPE_CONFIGS_*` entries for a target name and non-empty config array.
- `pinconf_map_to_setting()` converts a `struct pinctrl_map` name into a numeric pin or group selector in `struct pinctrl_setting`.
- `pinconf_apply_setting()` dispatches to `pin_config_set` or `pin_config_group_set`.
- `pin_config_get_for_pin()`, `pin_config_group_get()`, and `pinconf_set_config()` are utility entry points for querying or setting config through driver `pinconf_ops`.
- Debug helpers include `pinconf_show_map()`, `pinconf_show_setting()`, and `pinconf_init_device_debugfs()`.

## Control Flow

When a map is registered, `pinconf_validate_map()` checks structural validity. When a pinctrl state is built, `pinconf_map_to_setting()` resolves either a pin name through `pin_get_from_name()` or a group name through `pinctrl_get_group_selector()`. Applying the state calls `pinconf_apply_setting()`, which checks the controller has matching operations and invokes the driver's config setter.

Debugfs reads call `pinconf_pins_show()` or `pinconf_groups_show()`, lock the controller where needed, iterate pins or groups, run generic dumps first, then append driver-specific debug output.

## Dependencies

The file depends on the pinctrl core (`core.h`), internal pinconf declarations, `linux/pinctrl/machine.h`, public pinconf/pinctrl APIs, debugfs, seq_file, and controller-supplied `struct pinconf_ops`.

## Integration Points

This is called from pinctrl map/state management code and from driver debugfs initialization. It calls out to controller-provided `pin_config_get`, `pin_config_set`, `pin_config_group_get`, `pin_config_group_set`, and debug callbacks. Generic formatting is delegated to `pinconf_generic_dump_pins()`.

## Risks

- `pinconf_free_setting()` is intentionally empty because settings reference map-owned config arrays; ownership errors in map helpers would surface elsewhere.
- `pin_config_group_get()` looks up controllers by device name and locks the controller mutex, so stale or mismatched names return `-EINVAL`.
- `pinconf_show_setting()` assumes pin descriptors exist for resolved pin settings.
- Error reporting is broad and can hide driver-specific partial application if a driver applies some configs before failing.

## Test/Build Signals

Compile coverage is gated by `CONFIG_PINCONF` and debug output by `CONFIG_DEBUG_FS`. Good signals include successful pinctrl state selection, expected errors for malformed maps, and debugfs files `pinconf-pins` and `pinconf-groups` showing controller data.
