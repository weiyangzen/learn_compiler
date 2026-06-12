# Research: sources/linux/kernel/debug/kdb/kdb_keyboard.c

## Purpose
`kdb_keyboard.c` provides a PC i8042-style polled keyboard input source for KDB. It translates raw keyboard controller scancodes into printable characters and KDB command-line editing control codes while interrupts are unavailable.

## Important APIs and Data Structures
- `kdb_get_kbd_char()` is the exported polling hook returning a character/control code or `-1` when no usable key is available.
- `kdb_kbd_cleanup_state()` absorbs pending Enter break codes when leaving KDB to avoid leaking the key release back to the normal console path.
- `kbd_exists` tracks whether the controller appears present.
- `kbd_last_ret` records that an Enter make code was returned and cleanup may be required.
- Static shift/caps/ctrl state in `kdb_get_kbd_char()` drives lookup through `plain_map` and `key_maps`.

## Control Flow
The poller first rejects input when KDB flags disable i8042 or VT console use, or when controller registers read as absent. It checks the output buffer, ignores mouse bytes, updates shift and control state on modifier make/break codes, ignores ordinary release codes, handles caps lock toggling, maps special keys to control characters, then translates printable keycodes through the active keymap. Enter returns carriage return and sets `kbd_last_ret`.

On KDB exit, `kdb_kbd_cleanup_state()` loops until it consumes the release code corresponding to Enter or keypad Enter, skipping mouse input, repeated Enter make codes, and extended prefix bytes as described by the comments.

## Dependencies
The implementation depends on x86/PC keyboard controller I/O ports via `inb()`, Linux keyboard keymaps, KDB runtime flags from `kdb_private.h`, and `kdb_printf()` for unexpected scancode diagnostics.

## Integration Points
When `CONFIG_KDB_KEYBOARD` is enabled, this file supplies the keyboard poller that can be installed in `kdb_poll_funcs[]`. `kdb_main_loop()` calls `kdb_kbd_cleanup_state()` before leaving KDB so that the normal input stack does not receive stale Enter releases.

## Risks
This code is hardware-specific and assumes i8042-compatible semantics. Cleanup can spin waiting for the expected release sequence once `kbd_last_ret` is set. Modifier state is static and can become inaccurate if KDB misses make/break codes. Non-US and extended keyboard layouts are only partially handled through kernel keymaps and a couple of Japanese keyboard scancode translations.

## Test/Build Signals
Build coverage requires `CONFIG_KDB_KEYBOARD`. Runtime signals include keyboard entry into KDB, printable input, control and shift/caps handling, cursor/editing keys, Enter cleanup when leaving via `go`, and behavior on systems without i8042 or with mouse bytes interleaved.
