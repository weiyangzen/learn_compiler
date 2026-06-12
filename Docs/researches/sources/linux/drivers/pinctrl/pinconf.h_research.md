# Research: sources/linux/drivers/pinctrl/pinconf.h

## Purpose

`pinconf.h` is the private interface between the pinctrl core and the pin configuration implementation. It declares the internal pinconf map, setting, debugfs, generic dump, and device-tree parse helpers, with stubs for configurations where pinconf support is disabled.

## Important APIs and Data Structures

- Forward declarations cover `struct pinctrl_dev`, `struct pinctrl_map`, `struct pinctrl_setting`, `struct device_node`, `struct seq_file`, and `struct dentry`.
- Core APIs under `CONFIG_PINCONF` include `pinconf_check_ops()`, `pinconf_validate_map()`, `pinconf_map_to_setting()`, `pinconf_free_setting()`, `pinconf_apply_setting()`, and `pinconf_set_config()`.
- Query helpers `pin_config_get_for_pin()` and `pin_config_group_get()` are available only for real pinconf builds.
- Debugfs APIs are available when both `CONFIG_PINCONF` and `CONFIG_DEBUG_FS` are enabled.
- Generic pinconf dump and DT parsing APIs are available when `CONFIG_GENERIC_PINCONF` is enabled with the relevant debugfs or OF support.

## Control Flow

This header controls compile-time wiring. When support is enabled, callers bind to the real functions in `pinconf.c` and `pinconf-generic.c`. When disabled, most operations become no-op stubs or return `-ENOTSUPP`, allowing the pinctrl core and drivers to compile without pinconf functionality.

## Dependencies

It includes only `linux/errno.h` and relies on forward declarations to avoid pulling in large pinctrl headers. It references `size_t` through included kernel headers in translation units that include it.

## Integration Points

The header is included by pinctrl core files and by drivers/helpers that need internal pinconf behavior. It is also the bridge by which generic DT parsers and debug dump helpers are visible to internal pinctrl code.

## Risks

- Stub behavior can silently turn validation and application into success when `CONFIG_PINCONF` is off; callers must rely on Kconfig expectations.
- `pin_config_group_get()` has no non-pinconf stub, unlike `pin_config_get_for_pin()`, so callers should only use it inside guarded code.
- The header exposes internal helpers, so driver use outside intended pinctrl-core paths can create tight coupling.

## Test/Build Signals

Primary signals are build matrix coverage across `CONFIG_PINCONF`, `CONFIG_GENERIC_PINCONF`, `CONFIG_OF`, and `CONFIG_DEBUG_FS`. Runtime signals come from successful no-op behavior in builds without pinconf and full map/apply/debug behavior in builds with pinconf.
