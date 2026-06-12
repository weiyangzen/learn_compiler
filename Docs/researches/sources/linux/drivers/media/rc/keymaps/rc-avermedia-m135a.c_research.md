# Research: sources/linux/drivers/media/rc/keymaps/rc-avermedia-m135a.c

## Purpose
`sources/linux/drivers/media/rc/keymaps/rc-avermedia-m135a.c` defines the Avermedia M135A with RM-JX and RM-K6 remote controller keytable. It contributes a remote-control scan-code table to the Linux media rc-core keymap registry so hardware drivers or the CEC layer can translate decoded remote control values into Linux input `KEY_*` events.

## Important APIs/Data Structures
- `avermedia_m135a[]`: static scan-code table with 80 entries and 48 unique keycodes.
- `avermedia_m135a_map`: `struct rc_map_list` wrapper that exposes `.scan`, `.size = ARRAY_SIZE(...)`, rc protocol `RC_PROTO_NEC`, and map name `RC_MAP_AVERMEDIA_M135A`.
- Registration path: module init registers `avermedia_m135a_map` with `rc_map_register()`, and module exit unregisters it.
- Module metadata: license `GPL`; author(s) `Mauro Carvalho Chehab`.

## Control Flow
- There is no dynamic parsing loop in this file; rc-core consumes the table after registration or direct exposure.
- During module load, the map list is registered so callers can resolve the `RC_MAP_*` name to this table; during unload it is removed from the registry.
- At runtime, a receiver driver decodes a protocol frame into a scan code, rc-core looks up that code in this table, and the input layer emits the mapped `KEY_*` value.

## Dependencies
- Includes `<media/rc-map.h>` for `struct rc_map_table`, `struct rc_map_list`, protocol identifiers, map names, and registry helpers.
- Includes `<linux/module.h>` for module metadata and init/exit declarations.
- Depends on input-event key definitions used in the table; this file uses representative categories: numeric=20, navigation/menu=11, media=13, color=8, power=2.

## Integration Points
- Selected by name `RC_MAP_AVERMEDIA_M135A` from tuner, USB, platform, or CEC drivers that set `rc_dev->map_name`.
- Protocol expectation `RC_PROTO_NEC` must match the decoder that produces the scancodes.
- The keymap build is controlled by `sources/linux/drivers/media/rc/keymaps/Makefile` and usually by `CONFIG_RC_MAP` from `Kconfig`.
- Representative source comments/variants: avermedia-m135a.c - Keytable for Avermedia M135A Remote Controllers; Avermedia M135A with RM-JX and RM-K6 remote controls; On Avermedia M135A with IR model RM-JX, the same codes exist on both

## Risks
- The table is static data; the main regression risk is an incorrect scan-code to `KEY_*` binding or a protocol mismatch rather than control-flow failure.
- Duplicate or variant-specific scan codes can be intentional for related remotes, so cleanup that deduplicates entries could remove supported buttons.
- Changing the `RC_MAP_*` name breaks drivers or userspace configuration that refer to this map symbolically.

## Test/Build Signals
- Builds when `CONFIG_RC_MAP` includes `rc-avermedia-m135a.o` from `keymaps/Makefile`.
- Runtime validation is input-oriented: decoded scan codes should produce the listed Linux input keycodes through rc-core and `ir-keytable`/input-event observation.
- Protocol-sensitive tests should confirm decoder output uses `RC_PROTO_NEC` scan-code format before this table is selected.
- Static sanity checks: table entry count is 80, first scan code `0x0200`, last scan code `0x041e`.
- No standalone unit tests are present in this source file; coverage comes from kernel build coverage and manual/automated remote-control event testing.
