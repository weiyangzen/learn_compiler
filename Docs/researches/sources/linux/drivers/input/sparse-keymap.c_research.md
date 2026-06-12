# Research: sources/linux/drivers/input/sparse-keymap.c

## Purpose
This file provides generic helper functions for input devices with sparse scancode-to-key mappings. It lets drivers install a `struct key_entry` array, expose get/set keycode operations, and report key or switch events by scancode.

## Important APIs/Data Structures
The central data structure is `struct key_entry`, stored as a devm-managed copy in `input_dev->keycode`. Exported APIs are `sparse_keymap_setup`, `sparse_keymap_entry_from_scancode`, `sparse_keymap_entry_from_keycode`, `sparse_keymap_report_entry`, and `sparse_keymap_report_event`. Local helpers map entries by index and implement `input_dev` keycode callbacks.

## Control Flow
Setup counts the sentinel-terminated keymap, duplicates it, optionally calls a driver-specific setup callback for each entry, sets input event capability bits, and assigns `getkeycode`/`setkeycode`. Reporting finds an entry by scancode and emits `EV_MSC/MSC_SCAN`, key events, switch events, and syncs. Unknown scancodes are reported as `KEY_UNKNOWN` for debugging.

## Dependencies
The helper depends on the input core, `linux/input/sparse-keymap.h`, devm allocation, input keymap entry conversion helpers, and exported symbol infrastructure.

## Integration Points
Platform and hotkey drivers can call `sparse_keymap_setup()` during input device setup. Userspace keymap ioctls route through the installed get/set callbacks, allowing remapping of `KE_KEY` entries.

## Risks
The keymap must be terminated with `KE_END`. `setkeycode` adjusts `dev->keybit` and clears old key bits only when no remaining entry uses them, so duplicate keycodes are intentional but must be considered. Non-key entries cannot be remapped through keycode callbacks.

## Test/Build Signals
Build signal is successful export of the helper symbols. Runtime signals include correct event bits after setup, successful EVIOCGKEYCODE/EVIOCSKEYCODE for mapped keys, switch reporting for `KE_SW`/`KE_VSW`, and `KEY_UNKNOWN` for unmapped scancodes.
