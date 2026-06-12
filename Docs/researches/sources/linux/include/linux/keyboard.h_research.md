# Research: sources/linux/include/linux/keyboard.h

## Purpose
This header exposes internal keyboard map globals and notifier registration for kernel components that need to observe keyboard events from the virtual console/input keyboard layer.

## Important APIs/Data Structures
`key_maps[MAX_NR_KEYMAPS]` and `plain_map[NR_KEYS]` expose keyboard translation tables defined by the keyboard subsystem. `struct keyboard_notifier_param` carries the virtual console pointer, key-down state, shift mask, LED state, and interpreted value. `register_keyboard_notifier()` and `unregister_keyboard_notifier()` attach/detach notifier blocks.

## Control Flow
Consumers register a `struct notifier_block`. The keyboard core invokes it with a populated `keyboard_notifier_param` as key activity is processed, allowing observers to react to keycode, Unicode, or keysym values.

## Dependencies
The header includes `uapi/linux/keyboard.h` for keymap limits and key definitions and forward declares `struct notifier_block`. `struct vc_data` is referenced through the parameter structure.

## Integration Points
It connects console keyboard handling to notifier-chain consumers such as console features, diagnostics, or hotkey handlers. The map globals integrate with low-level keyboard translation state.

## Risks
Notifier callbacks run inside keyboard event processing and must not block unexpectedly or corrupt keymap state. Consumers must not assume `vc` is always usable outside callback context.

## Test/Build Signals
Builds should verify consumers include required notifier and console declarations. Runtime signals are successful notifier registration, event delivery on key press/release, and clean unregistration.
