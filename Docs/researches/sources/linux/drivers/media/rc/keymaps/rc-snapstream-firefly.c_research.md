# Research: sources/linux/drivers/media/rc/keymaps/rc-snapstream-firefly.c

## Purpose
Provides the `RC_MAP_SNAPSTREAM_FIREFLY` rc-core keymap for the SnapStream Firefly X10 RF remote controller keytable. It maps remote-control scancodes decoded with `RC_PROTO_OTHER` to Linux input `KEY_*` codes so rc-core can translate received IR frames into input events.

## Important APIs/Data Structures
- `snapstream_firefly[]`: static `struct rc_map_table` array with 48 parsed scancode/keycode mappings.
- `snapstream_firefly_map`: `struct rc_map_list` wrapper that publishes `snapstream_firefly`, `ARRAY_SIZE(snapstream_firefly)`, `RC_PROTO_OTHER`, and `RC_MAP_SNAPSTREAM_FIREFLY`.
- `init_rc_map_snapstream_firefly()`: module-init hook that calls `rc_map_register(&snapstream_firefly_map)`.
- `exit_rc_map_snapstream_firefly()`: module-exit hook that calls `rc_map_unregister(&snapstream_firefly_map)`.
- Representative mappings: `0x2c` -> `KEY_ZOOM`, `0x02` -> `KEY_CLOSE`, `0x0d` -> `KEY_NUMERIC_1`, `0x0e` -> `KEY_NUMERIC_2`. Tail mappings: `0x19` -> `KEY_A`, `0x1b` -> `KEY_B`, `0x21` -> `KEY_C`, `0x23` -> `KEY_D`.

## Control Flow
- Module load registers the keymap with rc-core; registration makes the map name available to receiver drivers and device-tree `linux,rc-map-name` users.
- No runtime decoding occurs in this file. The selected decoder produces a scancode, rc-core looks it up in the registered map, and the resulting keycode is reported through the input layer.
- Module unload unregisters the map so future devices cannot bind this map name.

## Dependencies
- `<media/rc-map.h>` for `struct rc_map_table`, `struct rc_map_list`, `rc_map_register()`, protocol constants, and `RC_MAP_*` names.
- `<linux/module.h>` for module init/exit and metadata macros.
- Linux input keycode definitions made visible through the rc-map header include path.

## Integration Points
- Receiver drivers choose this table by setting `rc_dev->map_name` to `RC_MAP_SNAPSTREAM_FIREFLY` or by reading a firmware/device-tree map-name property.
- The declared protocol `RC_PROTO_OTHER` must match the scancode format produced by the relevant IR decoder or hardware receiver.
- The map integrates with rc-core key lookup, input-event reporting, and LIRC scancode reporting.

## Risks
- Incorrect scancodes, duplicate scancodes, or wrong `KEY_*` assignments produce wrong user-visible input events.
- If `RC_PROTO_OTHER` does not match the physical remote protocol, otherwise valid IR frames will not resolve to these entries.
- Because this is static data, there is no bounds logic in the file; correctness depends on the table initializer and `ARRAY_SIZE` matching.
- Renaming the `RC_MAP_*` binding would break drivers or firmware that request the existing map name.

## Test/Build Signals
- Build signal: the keymap object must compile with media rc keymaps and resolve its `RC_MAP_*`, `RC_PROTO_*`, and `KEY_*` constants.
- Registration signal: loading the module should make `RC_MAP_SNAPSTREAM_FIREFLY` available through rc-core without duplicate-name errors.
- Runtime signal: pairing a receiver that emits the declared protocol with this map should produce the listed Linux input keycodes for the matching remote buttons.
- Module metadata includes author `Anssi Hannula <anssi.hannula@iki.fi>` and description `SnapStream Firefly X10 RF remote controller keytable`.
