# Research: sources/linux/include/media/rc-map.h

## Purpose
Defines remote-controller protocol bit masks, scancode construction helpers, keymap data structures, keymap registration APIs, and built-in keymap names.

## Important APIs/Data Structures
- RC_PROTO_BIT_* macros map enum rc_proto values into protocol bit masks.
- CONFIG_IR_* gated __RC_PROTO_* macros build aggregate decoder/encoder masks.
- RC_SCANCODE_* macros construct protocol-specific scancodes.
- struct rc_map_table, rc_map, and rc_map_list represent scancode-to-keycode tables.
- rc_map_register(), rc_map_unregister(), and rc_map_get() manage named keymaps.
- RC_MAP_* string constants name in-kernel keytables.

## Control Flow
Keymap modules register rc_map_list entries; rc devices reference map_name, fetch maps by name, and use scancode entries to report Linux input keycodes.

## Dependencies
- linux/input.h
- uapi/linux/lirc.h
- CONFIG_MEDIA_CEC_RC and CONFIG_IR_* feature gates.

## Integration Points
- Primary keymap contract for rc-core.h and RC drivers.
- Built-in map names are used by board/device drivers as stable identifiers.

## Risks
- Aggregate protocol masks depend on Kconfig, so allowed protocols vary by build.
- Keymap name list is intended to remain alphabetically ordered.
- Scancode helper macros do minimal validation and can truncate or compose invalid fields.

## Test/Build Signals
Build keymap modules and rc-core. Runtime tests include map registration/lookup, protocol mask exposure by Kconfig, and scancode-to-keycode translation for selected maps.
