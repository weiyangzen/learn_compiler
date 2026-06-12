# Research: sources/linux/drivers/pinctrl/aspeed/pinctrl-aspeed.c

## Purpose

This file provides the shared Aspeed pinctrl, pinmux, GPIO-request, probe, and pinconf implementation used by SoC-specific Aspeed drivers such as the G6/AST2600 file. It turns the static tables from each SoC file into Linux pinctrl operations and uses the expression engine from `pinmux-aspeed.c` to manipulate register-backed mux state.

## Important APIs/data structures

- Group APIs: `aspeed_pinctrl_get_groups_count()`, `aspeed_pinctrl_get_group_name()`, and `aspeed_pinctrl_get_group_pins()` expose `pdata->pinmux.groups`.
- Function APIs: `aspeed_pinmux_get_fn_count()`, `aspeed_pinmux_get_fn_name()`, and `aspeed_pinmux_get_fn_groups()` expose `pdata->pinmux.functions`.
- Mux APIs: `aspeed_pinmux_set_mux()` selects a named function for every pin in a group, while `aspeed_gpio_request_enable()` selects per-pin GPIO.
- Probe API: `aspeed_pinctrl_probe()` resolves the parent syscon regmap, stores it in `pdata->scu` and `pdata->pinmux.maps[ASPEED_IP_SCU]`, registers the pinctrl device, and stores driver data.
- Pinconf APIs: `aspeed_pin_config_get()`, `aspeed_pin_config_set()`, `aspeed_pin_config_group_get()`, and `aspeed_pin_config_group_set()` implement generic pin configuration against `struct aspeed_pin_config` and `struct aspeed_pin_config_map`.
- Internal helpers include expression enable/disable, expression lookup by function name, GPIO expression detection, config lookup by pin/parameter, and config-map lookup by argument or register value.

## Control flow

For normal muxing, `aspeed_pinmux_set_mux()` receives a function selector and group selector from the pinctrl framework. It iterates every pin in the group, fetches the per-pin `struct aspeed_pin_desc` from `pinctrl_pin_desc.drv_data`, and walks priority lists from highest to lowest. Every higher-priority expression is disabled until an expression for the requested function is found; that expression is then enabled through the SoC-specific `aspeed_sig_expr_set()` callback.

For GPIO requests, `aspeed_gpio_request_enable()` walks the same priority list until it finds an expression classified as pin-specific GPIO. Higher-priority expressions are disabled first. If GPIO is represented by the lowest-priority default with no descriptors, disabling higher priorities is sufficient; otherwise the GPIO expression is explicitly enabled.

For pinconf, `aspeed_pin_config_set()` finds a config entry matching the pin and generic parameter, translates the requested argument through `confmaps`, shifts the mapped value into the config mask, and calls `regmap_update_bits()`. `aspeed_pin_config_get()` reads the register, decodes the masked value through the reverse mapping, and repacks a generic pinconf value.

## Dependencies

The file uses Linux syscon, platform device, seq_file, slab allocation, string helpers, and regmap APIs. It depends on `pinctrl-aspeed.h` for shared data structures and prototypes, and on `pinmux-aspeed.h` for expression data and inline `aspeed_sig_expr_set()`. The SoC-specific driver must provide valid pin/group/function/config arrays and a `struct aspeed_pinmux_ops` with a `.set` callback.

## Integration points

The exported functions are plugged into SoC-specific `struct pinctrl_ops`, `struct pinmux_ops`, and `struct pinconf_ops` instances. The probe helper assumes the pinctrl device is a child of an SCU syscon node and integrates with the Linux pinctrl core through `pinctrl_register()`. GPIO integration occurs through `.gpio_request_enable`; device-tree mapping is selected by the SoC file through either generic pin or generic all-node mappers.

## Risks

The priority-walk algorithm relies on each pin's expression lists being correctly ordered from highest to lowest priority. Missing `drv_data`, missing priority lists, or a function name mismatch returns errors such as `-EINVAL` or `-ENXIO`. GPIO detection is name-based: a pin-specific GPIO expression must have a signal beginning with `GPI` and identical signal/function names. That convention avoids pass-through GPIO modes but creates a maintenance hazard if future tables use inconsistent names. Pinconf maps must match the actual register field semantics; otherwise reads may decode incorrectly or writes may set unsupported states.

## Test/build signals

Build signals include successful compilation of all SoC-specific users against these exported helpers. Runtime signals include successful syscon regmap lookup, successful pinctrl registration, mux requests that disable higher-priority functions before enabling lower-priority functions, GPIO request paths for descriptor and default GPIO cases, and pinconf get/set returning expected packed generic values. Warnings printed for missing functions or GPIO signal types are important diagnostics for table errors.
