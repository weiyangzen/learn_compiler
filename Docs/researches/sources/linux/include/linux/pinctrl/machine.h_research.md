# Research: sources/linux/include/linux/pinctrl/machine.h

## Purpose
`pinctrl/machine.h` defines the board or machine mapping interface for pinctrl, allowing static mappings from device/state names to pinmux groups or pin configuration arrays.

## Important APIs/Data Structures
- `enum pinctrl_map_type` distinguishes invalid, dummy state, mux group, pin configs, and group configs.
- `struct pinctrl_map_mux` describes a mux group and function.
- `struct pinctrl_map_configs` describes a pin or group plus an array of configuration values.
- `struct pinctrl_map` ties a consumer device name and state name to a controller device name and mapping data.
- Convenience macros create dummy, mux, pin-config, group-config, default-state, and hog mappings.
- APIs include `pinctrl_register_mappings()`, `devm_pinctrl_register_mappings()`, `pinctrl_unregister_mappings()`, and `pinctrl_provide_dummies()`.

## Control Flow
Board or machine code builds an array of `struct pinctrl_map` entries, registers it with the pinctrl core, and later unregisters it or lets devres release it. When consumers request a named state, the pinctrl core resolves the map entry to controller operations. Hog mappings target the controller itself and are applied when the controller registers.

## Dependencies
The header depends on `linux/array_size.h` for `ARRAY_SIZE()` and `linux/pinctrl/pinctrl-state.h` for common state names. Full registration APIs are gated by `CONFIG_PINCTRL`; disabled stubs no-op and return success.

## Integration Points
It integrates board files, machine descriptions, pinmux controllers, pin configuration, consumer device state names, and dummy-state provisioning for systems without detailed mappings.

## Risks
Map entries depend on exact device names, controller names, groups, functions, and state names. Mismatches fail lookup at runtime. The config array pointer must remain valid for the mapping lifetime. Disabled stubs can hide missing pin configuration in builds without pinctrl.

## Test/Build Signals
Build signals include board files registering mappings with `CONFIG_PINCTRL` enabled and disabled. Runtime signals include successful lookup of default/sleep/custom states, hog application during controller registration, and proper cleanup of devm-registered mappings.
