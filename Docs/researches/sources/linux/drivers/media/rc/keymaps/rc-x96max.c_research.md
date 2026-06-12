# Research: sources/linux/drivers/media/rc/keymaps/rc-x96max.c

## Purpose
Provides the `RC_MAP_X96MAX` rc-core keymap for the X96-max STB remote controller keytable. It maps remote-control scancodes decoded with `RC_PROTO_NEC` to Linux input `KEY_*` codes so rc-core can translate received IR frames into input events.

## Important APIs/Data Structures
- `x96max[]`: static `struct rc_map_table` array with 28 parsed scancode/keycode mappings.
- `x96max_map`: `struct rc_map_list` wrapper that publishes `x96max`, `ARRAY_SIZE(x96max)`, `RC_PROTO_NEC`, and `RC_MAP_X96MAX`.
- `init_rc_map_x96max()`: module-init hook that calls `rc_map_register(&x96max_map)`.
- `exit_rc_map_x96max()`: module-exit hook that calls `rc_map_unregister(&x96max_map)`.
- Representative mappings: `0x140` -> `KEY_POWER`, `0x118` -> `KEY_VOLUMEUP`, `0x110` -> `KEY_VOLUMEDOWN`, `0x143` -> `KEY_MUTE`. Tail mappings: `0x108` -> `KEY_NUMERIC_6`, `0x146` -> `KEY_NUMERIC_7`, `0x105` -> `KEY_NUMERIC_8`, `0x104` -> `KEY_NUMERIC_9`.

## Control Flow
- Module load registers the keymap with rc-core; registration makes the map name available to receiver drivers and device-tree `linux,rc-map-name` users.
- No runtime decoding occurs in this file. The selected decoder produces a scancode, rc-core looks it up in the registered map, and the resulting keycode is reported through the input layer.
- Module unload unregisters the map so future devices cannot bind this map name.

## Dependencies
- `<media/rc-map.h>` for `struct rc_map_table`, `struct rc_map_list`, `rc_map_register()`, protocol constants, and `RC_MAP_*` names.
- `<linux/module.h>` for module init/exit and metadata macros.
- Linux input keycode definitions made visible through the rc-map header include path.

## Integration Points
- Receiver drivers choose this table by setting `rc_dev->map_name` to `RC_MAP_X96MAX` or by reading a firmware/device-tree map-name property.
- The declared protocol `RC_PROTO_NEC` must match the scancode format produced by the relevant IR decoder or hardware receiver.
- The map integrates with rc-core key lookup, input-event reporting, and LIRC scancode reporting.

## Risks
- Incorrect scancodes, duplicate scancodes, or wrong `KEY_*` assignments produce wrong user-visible input events.
- If `RC_PROTO_NEC` does not match the physical remote protocol, otherwise valid IR frames will not resolve to these entries.
- Because this is static data, there is no bounds logic in the file; correctness depends on the table initializer and `ARRAY_SIZE` matching.
- Renaming the `RC_MAP_*` binding would break drivers or firmware that request the existing map name.

## Test/Build Signals
- Build signal: the keymap object must compile with media rc keymaps and resolve its `RC_MAP_*`, `RC_PROTO_*`, and `KEY_*` constants.
- Registration signal: loading the module should make `RC_MAP_X96MAX` available through rc-core without duplicate-name errors.
- Runtime signal: pairing a receiver that emits the declared protocol with this map should produce the listed Linux input keycodes for the matching remote buttons.
- Module metadata includes author `Christian Hewitt <christianshewitt@gmail.com` and description `X96-max STB remote controller keytable`.
