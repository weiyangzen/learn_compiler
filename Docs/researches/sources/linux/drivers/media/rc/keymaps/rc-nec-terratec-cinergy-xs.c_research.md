# Research: sources/linux/drivers/media/rc/keymaps/rc-nec-terratec-cinergy-xs.c

## Purpose
Provides the `RC_MAP_NEC_TERRATEC_CINERGY_XS` rc-core keymap for the Terratec Cinergy Hybrid T USB XS FM remote controller keytable. It maps remote-control scancodes decoded with `RC_PROTO_NEC` to Linux input `KEY_*` codes so rc-core can translate received IR frames into input events.

## Important APIs/Data Structures
- `nec_terratec_cinergy_xs[]`: static `struct rc_map_table` array with 85 parsed scancode/keycode mappings.
- `nec_terratec_cinergy_xs_map`: `struct rc_map_list` wrapper that publishes `nec_terratec_cinergy_xs`, `ARRAY_SIZE(nec_terratec_cinergy_xs)`, `RC_PROTO_NEC`, and `RC_MAP_NEC_TERRATEC_CINERGY_XS`.
- `init_rc_map_nec_terratec_cinergy_xs()`: module-init hook that calls `rc_map_register(&nec_terratec_cinergy_xs_map)`.
- `exit_rc_map_nec_terratec_cinergy_xs()`: module-exit hook that calls `rc_map_unregister(&nec_terratec_cinergy_xs_map)`.
- Representative mappings: `0x1441` -> `KEY_HOME`, `0x1401` -> `KEY_POWER2`, `0x1442` -> `KEY_MENU`, `0x1443` -> `KEY_SUBTITLE`. Tail mappings: `0x04eb58` -> `KEY_PAUSE`, `0x04eb54` -> `KEY_REWIND`, `0x04eb48` -> `KEY_STOP`, `0x04eb5c` -> `KEY_NEXT`.

## Control Flow
- Module load registers the keymap with rc-core; registration makes the map name available to receiver drivers and device-tree `linux,rc-map-name` users.
- No runtime decoding occurs in this file. The selected decoder produces a scancode, rc-core looks it up in the registered map, and the resulting keycode is reported through the input layer.
- Module unload unregisters the map so future devices cannot bind this map name.

## Dependencies
- `<media/rc-map.h>` for `struct rc_map_table`, `struct rc_map_list`, `rc_map_register()`, protocol constants, and `RC_MAP_*` names.
- `<linux/module.h>` for module init/exit and metadata macros.
- Linux input keycode definitions made visible through the rc-map header include path.

## Integration Points
- Receiver drivers choose this table by setting `rc_dev->map_name` to `RC_MAP_NEC_TERRATEC_CINERGY_XS` or by reading a firmware/device-tree map-name property.
- The declared protocol `RC_PROTO_NEC` must match the scancode format produced by the relevant IR decoder or hardware receiver.
- The map integrates with rc-core key lookup, input-event reporting, and LIRC scancode reporting.

## Risks
- Incorrect scancodes, duplicate scancodes, or wrong `KEY_*` assignments produce wrong user-visible input events.
- If `RC_PROTO_NEC` does not match the physical remote protocol, otherwise valid IR frames will not resolve to these entries.
- Because this is static data, there is no bounds logic in the file; correctness depends on the table initializer and `ARRAY_SIZE` matching.
- Renaming the `RC_MAP_*` binding would break drivers or firmware that request the existing map name.

## Test/Build Signals
- Build signal: the keymap object must compile with media rc keymaps and resolve its `RC_MAP_*`, `RC_PROTO_*`, and `KEY_*` constants.
- Registration signal: loading the module should make `RC_MAP_NEC_TERRATEC_CINERGY_XS` available through rc-core without duplicate-name errors.
- Runtime signal: pairing a receiver that emits the declared protocol with this map should produce the listed Linux input keycodes for the matching remote buttons.
- Module metadata includes author `Mauro Carvalho Chehab` and description `Terratec Cinergy Hybrid T USB XS FM remote controller keytable`.
