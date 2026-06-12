# Research: sources/linux/drivers/media/rc/keymaps/rc-total-media-in-hand-02.c

## Purpose
Provides the `RC_MAP_TOTAL_MEDIA_IN_HAND_02` rc-core keymap for the Total Media In Hand_02 remote controller keytable. It maps remote-control scancodes decoded with `RC_PROTO_RC5` to Linux input `KEY_*` codes so rc-core can translate received IR frames into input events.

## Important APIs/Data Structures
- `total_media_in_hand_02[]`: static `struct rc_map_table` array with 35 parsed scancode/keycode mappings.
- `total_media_in_hand_02_map`: `struct rc_map_list` wrapper that publishes `total_media_in_hand_02`, `ARRAY_SIZE(total_media_in_hand_02)`, `RC_PROTO_RC5`, and `RC_MAP_TOTAL_MEDIA_IN_HAND_02`.
- `init_rc_map_total_media_in_hand_02()`: module-init hook that calls `rc_map_register(&total_media_in_hand_02_map)`.
- `exit_rc_map_total_media_in_hand_02()`: module-exit hook that calls `rc_map_unregister(&total_media_in_hand_02_map)`.
- Representative mappings: `0x0000` -> `KEY_NUMERIC_0`, `0x0001` -> `KEY_NUMERIC_1`, `0x0002` -> `KEY_NUMERIC_2`, `0x0003` -> `KEY_NUMERIC_3`. Tail mappings: `0x002b` -> `KEY_VOLUMEUP`, `0x002c` -> `KEY_VOLUMEDOWN`, `0x002d` -> `KEY_CHANNEL`, `0x0038` -> `KEY_VIDEO`.

## Control Flow
- Module load registers the keymap with rc-core; registration makes the map name available to receiver drivers and device-tree `linux,rc-map-name` users.
- No runtime decoding occurs in this file. The selected decoder produces a scancode, rc-core looks it up in the registered map, and the resulting keycode is reported through the input layer.
- Module unload unregisters the map so future devices cannot bind this map name.

## Dependencies
- `<media/rc-map.h>` for `struct rc_map_table`, `struct rc_map_list`, `rc_map_register()`, protocol constants, and `RC_MAP_*` names.
- `<linux/module.h>` for module init/exit and metadata macros.
- Linux input keycode definitions made visible through the rc-map header include path.

## Integration Points
- Receiver drivers choose this table by setting `rc_dev->map_name` to `RC_MAP_TOTAL_MEDIA_IN_HAND_02` or by reading a firmware/device-tree map-name property.
- The declared protocol `RC_PROTO_RC5` must match the scancode format produced by the relevant IR decoder or hardware receiver.
- The map integrates with rc-core key lookup, input-event reporting, and LIRC scancode reporting.

## Risks
- Incorrect scancodes, duplicate scancodes, or wrong `KEY_*` assignments produce wrong user-visible input events.
- If `RC_PROTO_RC5` does not match the physical remote protocol, otherwise valid IR frames will not resolve to these entries.
- Because this is static data, there is no bounds logic in the file; correctness depends on the table initializer and `ARRAY_SIZE` matching.
- Renaming the `RC_MAP_*` binding would break drivers or firmware that request the existing map name.

## Test/Build Signals
- Build signal: the keymap object must compile with media rc keymaps and resolve its `RC_MAP_*`, `RC_PROTO_*`, and `KEY_*` constants.
- Registration signal: loading the module should make `RC_MAP_TOTAL_MEDIA_IN_HAND_02` available through rc-core without duplicate-name errors.
- Runtime signal: pairing a receiver that emits the declared protocol with this map should produce the listed Linux input keycodes for the matching remote buttons.
- Module metadata includes author `Alfredo J. Delaiti <alfredodelaiti@netscape.net>` and description `Total Media In Hand_02 remote controller keytable`.
