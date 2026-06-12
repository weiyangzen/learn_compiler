# Research: sources/linux/drivers/media/rc/keymaps/rc-cec.c

## Purpose
`sources/linux/drivers/media/rc/keymaps/rc-cec.c` defines the CEC remote-control keymap used for HDMI-CEC user-control codes. Unlike normal keymap modules, it exposes `cec_map` directly for rc-core/CEC integration so asynchronous CEC adapter registration does not need to load a module.

## Important APIs/Data Structures
- `cec[]`: static scan-code table with 97 entries and 79 unique keycodes.
- `cec_map`: `struct rc_map_list` wrapper that exposes `.scan`, `.size = ARRAY_SIZE(...)`, rc protocol `RC_PROTO_CEC`, and map name `RC_MAP_CEC`.
- Registration path: built-in `cec_map` object consumed directly by rc-core/CEC code.
- Module metadata: license `not declared in file`; author(s) not declared in file.

## Control Flow
- There is no dynamic parsing loop in this file; rc-core consumes the table after registration or direct exposure.
- For CEC, the file exposes `cec_map` directly, avoiding asynchronous `request_module()` paths that are unsafe for the CEC adapter registration context.
- At runtime, a receiver driver decodes a protocol frame into a scan code, rc-core looks up that code in this table, and the input layer emits the mapped `KEY_*` value.

## Dependencies
- Includes `<media/rc-map.h>` for `struct rc_map_table`, `struct rc_map_list`, protocol identifiers, map names, and registry helpers.
- Includes `<linux/module.h>` for module metadata and init/exit declarations.
- Depends on input-event key definitions used in the table; this file uses representative categories: numeric=12, navigation/menu=11, media=23, color=4, power=4.

## Integration Points
- Selected by name `RC_MAP_CEC` from tuner, USB, platform, or CEC drivers that set `rc_dev->map_name`.
- Protocol expectation `RC_PROTO_CEC` must match the decoder that produces the scancodes.
- The keymap build is controlled by `sources/linux/drivers/media/rc/keymaps/Makefile` and usually by `CONFIG_RC_MAP` from `Kconfig`.
- Representative source comments/variants: Keytable for the CEC remote control; This keymap is unusual in that it can't be built as a module,; instead it is registered directly in rc-main.c if CONFIG_MEDIA_CEC_RC

## Risks
- The table is static data; the main regression risk is an incorrect scan-code to `KEY_*` binding or a protocol mismatch rather than control-flow failure.
- Duplicate or variant-specific scan codes can be intentional for related remotes, so cleanup that deduplicates entries could remove supported buttons.
- Changing the `RC_MAP_*` name breaks drivers or userspace configuration that refer to this map symbolically.
- CEC entries with extra operand bits intentionally encode more than one-byte user-control codes; truncating them would lose play-mode variants.

## Test/Build Signals
- Compiled into rc-core through the CEC integration path rather than as a loadable keymap module.
- Runtime validation is input-oriented: decoded scan codes should produce the listed Linux input keycodes through rc-core and `ir-keytable`/input-event observation.
- Protocol-sensitive tests should confirm decoder output uses `RC_PROTO_CEC` scan-code format before this table is selected.
- Static sanity checks: table entry count is 97, first scan code `0x00`, last scan code `0x76`.
- No standalone unit tests are present in this source file; coverage comes from kernel build coverage and manual/automated remote-control event testing.
