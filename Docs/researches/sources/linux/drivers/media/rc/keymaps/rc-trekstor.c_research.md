# Research: sources/linux/drivers/media/rc/keymaps/rc-trekstor.c

## Purpose
Provides the `RC_MAP_TREKSTOR` rc-core keymap for the TrekStor remote controller keytable. It maps remote-control scancodes decoded with `RC_PROTO_NEC` to Linux input `KEY_*` codes so rc-core can translate received IR frames into input events.

## Important APIs/Data Structures
- `trekstor[]`: static `struct rc_map_table` array with 28 parsed scancode/keycode mappings.
- `trekstor_map`: `struct rc_map_list` wrapper that publishes `trekstor`, `ARRAY_SIZE(trekstor)`, `RC_PROTO_NEC`, and `RC_MAP_TREKSTOR`.
- `init_rc_map_trekstor()`: module-init hook that calls `rc_map_register(&trekstor_map)`.
- `exit_rc_map_trekstor()`: module-exit hook that calls `rc_map_unregister(&trekstor_map)`.
- Representative mappings: `0x0084` -> `KEY_NUMERIC_0`, `0x0085` -> `KEY_MUTE`, `0x0086` -> `KEY_HOMEPAGE`, `0x0087` -> `KEY_UP`. Tail mappings: `0x009c` -> `KEY_TV`, `0x009d` -> `KEY_RECORD`, `0x009e` -> `KEY_REWIND`, `0x009f` -> `KEY_LEFT`.

## Control Flow
- Module load registers the keymap with rc-core; registration makes the map name available to receiver drivers and device-tree `linux,rc-map-name` users.
- No runtime decoding occurs in this file. The selected decoder produces a scancode, rc-core looks it up in the registered map, and the resulting keycode is reported through the input layer.
- Module unload unregisters the map so future devices cannot bind this map name.

## Dependencies
- `<media/rc-map.h>` for `struct rc_map_table`, `struct rc_map_list`, `rc_map_register()`, protocol constants, and `RC_MAP_*` names.
- `<linux/module.h>` for module init/exit and metadata macros.
- Linux input keycode definitions made visible through the rc-map header include path.

## Integration Points
- Receiver drivers choose this table by setting `rc_dev->map_name` to `RC_MAP_TREKSTOR` or by reading a firmware/device-tree map-name property.
- The declared protocol `RC_PROTO_NEC` must match the scancode format produced by the relevant IR decoder or hardware receiver.
- The map integrates with rc-core key lookup, input-event reporting, and LIRC scancode reporting.

## Risks
- Incorrect scancodes, duplicate scancodes, or wrong `KEY_*` assignments produce wrong user-visible input events.
- If `RC_PROTO_NEC` does not match the physical remote protocol, otherwise valid IR frames will not resolve to these entries.
- Because this is static data, there is no bounds logic in the file; correctness depends on the table initializer and `ARRAY_SIZE` matching.
- Renaming the `RC_MAP_*` binding would break drivers or firmware that request the existing map name.

## Test/Build Signals
- Build signal: the keymap object must compile with media rc keymaps and resolve its `RC_MAP_*`, `RC_PROTO_*`, and `KEY_*` constants.
- Registration signal: loading the module should make `RC_MAP_TREKSTOR` available through rc-core without duplicate-name errors.
- Runtime signal: pairing a receiver that emits the declared protocol with this map should produce the listed Linux input keycodes for the matching remote buttons.
- Module metadata includes author `Antti Palosaari <crope@iki.fi>` and description `TrekStor remote controller keytable`.
