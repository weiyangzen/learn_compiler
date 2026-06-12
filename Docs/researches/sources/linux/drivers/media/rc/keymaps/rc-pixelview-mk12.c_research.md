# Research: sources/linux/drivers/media/rc/keymaps/rc-pixelview-mk12.c

## Purpose
Provides the `RC_MAP_PIXELVIEW_MK12` rc-core keymap for the MK-F12 IR remote controller keytable. It maps remote-control scancodes decoded with `RC_PROTO_NECX` to Linux input `KEY_*` codes so rc-core can translate received IR frames into input events.

## Important APIs/Data Structures
- `pixelview_mk12[]`: static `struct rc_map_table` array with 31 parsed scancode/keycode mappings.
- `pixelview_map`: `struct rc_map_list` wrapper that publishes `pixelview_mk12`, `ARRAY_SIZE(pixelview_mk12)`, `RC_PROTO_NECX`, and `RC_MAP_PIXELVIEW_MK12`.
- `init_rc_map_pixelview()`: module-init hook that calls `rc_map_register(&pixelview_map)`.
- `exit_rc_map_pixelview()`: module-exit hook that calls `rc_map_unregister(&pixelview_map)`.
- Representative mappings: `0x866b03` -> `KEY_TUNER`, `0x866b1e` -> `KEY_POWER2`, `0x866b01` -> `KEY_NUMERIC_1`, `0x866b0b` -> `KEY_NUMERIC_2`. Tail mappings: `0x866b08` -> `KEY_PLAY`, `0x866b0f` -> `KEY_PAUSE`, `0x866b0d` -> `KEY_TV`, `0x866b07` -> `KEY_RADIO`.

## Control Flow
- Module load registers the keymap with rc-core; registration makes the map name available to receiver drivers and device-tree `linux,rc-map-name` users.
- No runtime decoding occurs in this file. The selected decoder produces a scancode, rc-core looks it up in the registered map, and the resulting keycode is reported through the input layer.
- Module unload unregisters the map so future devices cannot bind this map name.

## Dependencies
- `<media/rc-map.h>` for `struct rc_map_table`, `struct rc_map_list`, `rc_map_register()`, protocol constants, and `RC_MAP_*` names.
- `<linux/module.h>` for module init/exit and metadata macros.
- Linux input keycode definitions made visible through the rc-map header include path.

## Integration Points
- Receiver drivers choose this table by setting `rc_dev->map_name` to `RC_MAP_PIXELVIEW_MK12` or by reading a firmware/device-tree map-name property.
- The declared protocol `RC_PROTO_NECX` must match the scancode format produced by the relevant IR decoder or hardware receiver.
- The map integrates with rc-core key lookup, input-event reporting, and LIRC scancode reporting.

## Risks
- Incorrect scancodes, duplicate scancodes, or wrong `KEY_*` assignments produce wrong user-visible input events.
- If `RC_PROTO_NECX` does not match the physical remote protocol, otherwise valid IR frames will not resolve to these entries.
- Because this is static data, there is no bounds logic in the file; correctness depends on the table initializer and `ARRAY_SIZE` matching.
- Renaming the `RC_MAP_*` binding would break drivers or firmware that request the existing map name.

## Test/Build Signals
- Build signal: the keymap object must compile with media rc keymaps and resolve its `RC_MAP_*`, `RC_PROTO_*`, and `KEY_*` constants.
- Registration signal: loading the module should make `RC_MAP_PIXELVIEW_MK12` available through rc-core without duplicate-name errors.
- Runtime signal: pairing a receiver that emits the declared protocol with this map should produce the listed Linux input keycodes for the matching remote buttons.
- Module metadata includes author `Mauro Carvalho Chehab` and description `MK-F12 IR remote controller keytable`.
