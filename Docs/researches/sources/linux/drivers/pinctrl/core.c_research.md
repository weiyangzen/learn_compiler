# Research: sources/linux/drivers/pinctrl/core.c

## Purpose

This file is the central Linux pinctrl subsystem implementation. It registers pin controllers, tracks pin descriptors, creates per-consumer pinctrl handles and states, applies mux/config settings, manages GPIO ranges, supports DT-derived mappings, handles hog states, exposes debugfs, and provides managed registration helpers.

## Important APIs/Data Structures

Global lists track registered controllers, registered mappings, and active consumer handles. Public APIs include `pinctrl_get()`, `pinctrl_put()`, `pinctrl_lookup_state()`, `pinctrl_select_state()`, GPIO helpers such as `pinctrl_gpio_request()`, mapping registration helpers, PM state selectors, and controller registration helpers such as `pinctrl_register()`, `pinctrl_register_and_init()`, `devm_pinctrl_register()`, and `pinctrl_enable()`.

The key private structures are declared in `core.h`: `pinctrl_dev`, `pinctrl`, `pinctrl_state`, `pinctrl_setting`, `pin_desc`, `pinctrl_maps`, and generic `group_desc`.

## Control Flow

Controller registration initializes a `pinctrl_dev`, validates ops, registers pins into a radix tree, then `pinctrl_enable()` claims hog states and adds the controller to the global list. Consumer acquisition through `pinctrl_get()` reuses an existing handle or calls `create_pinctrl()`, which parses DT maps, walks registered mappings, and builds state/settings lists.

State selection first disables old mux ownership records, applies mux settings for the new state, then applies pin configuration settings. On failure it disables partially applied muxes and tries to restore the previous state. GPIO helper calls translate GPIO offsets through registered ranges and delegate request, free, direction, and config operations to pinmux/pinconf helpers.

## Dependencies

The file depends on the pinmux, pinconf, devicetree, GPIO, module, debugfs, device-link, mutex, radix-tree, list, and kref infrastructure. Its DT support is delegated to `devicetree.c`; mux/config-specific validation and application are delegated to `pinmux.c` and `pinconf.c`.

## Integration Points

Pin controller drivers register descriptors and ops here. Consumer drivers and the device core acquire handles and select named states. GPIO providers register ranges. DT parsing feeds dynamic mappings into the same mapping path used by board files. Debugfs exposes controller, pin, group, GPIO-range, mapping, and consumer state.

## Risks

Ordering is delicate: muxes are applied before configs, and rollback cannot fully restore all hardware state. Probe deferral is central to missing controller handling, so wrong map names or controller names can turn into deferred probes or hog failures. Global lists are protected by separate mutexes; new code must preserve lock ordering. `pinctrl_register()` is documented as having known ordering problems compared with `pinctrl_register_and_init()`.

## Test/Build Signals

Build signals include combinations with `CONFIG_PINMUX`, `CONFIG_PINCONF`, `CONFIG_OF`, `CONFIG_GPIOLIB`, `CONFIG_GENERIC_PINCTRL_GROUPS`, `CONFIG_GENERIC_PINMUX_FUNCTIONS`, and `CONFIG_DEBUG_FS`. Runtime signals are successful controller registration, correct pin visibility in debugfs, successful default/init/sleep/idle transitions, GPIO range requests, and clean unregister without leaked mappings or active references.
