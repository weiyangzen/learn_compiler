# Research: sources/linux/drivers/s390/char/keyboard.h

## Purpose
Declares the s390 EBCDIC keyboard service contract shared by console/tty drivers and `keyboard.c`.

## Important APIs/Data Structures
Declares generated global keyboard assets: EBCDIC function table/buffer state, keymap count, accent table, keymap pointers, and plain map. `struct kbd_data` is the per-consumer keyboard context containing tty port, key maps, function table, special handler slots, accent table, active diacritic, and SysRq state. Inline helpers `kbd_put_queue()` and `kbd_puts_queue()` write to tty flip buffers.

## Control Flow
The header defines no standalone flow. Consumers allocate a `kbd_data`, attach a `tty_port`, then route keycodes and ioctls through the exported functions.

## Dependencies
Depends on tty, tty flip buffer, and Linux keyboard data types such as `MAX_NR_FUNC`, `MAX_NR_KEYMAPS`, `NR_KEYS`, and `struct kbdiacruc`.

## Integration Points
Used by `keyboard.c` and any s390 console driver that wants EBCDIC keycode handling. Inline queue helpers integrate directly with the tty line discipline through flip-buffer push calls.

## Risks
The header exposes internal generated globals, so build ordering and symbol generation must remain consistent. The comment notes unexplained key map tricks, which increases maintenance risk around keycode range mapping.

## Test/Build Signals
Build signals include successful resolution of generated keyboard map symbols and tty types. Runtime signals are dependent on users of `kbd_keycode()` producing expected tty input.
