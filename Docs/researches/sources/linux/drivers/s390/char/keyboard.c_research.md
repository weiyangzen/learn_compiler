# Research: sources/linux/drivers/s390/char/keyboard.c

## Purpose
Provides EBCDIC keyboard handling for s390 console drivers. It translates incoming keycodes through mutable keymaps/function tables, emits characters to a tty port, supports dead-key composition, function/special handlers, SysRq sequencing, and VT keyboard ioctls.

## Important APIs/Data Structures
Exports `kbd_alloc()`, `kbd_free()`, `kbd_ascebc()`, `kbd_keycode()`, and `kbd_ioctl()`. `struct kbd_data` owns per-console key maps, function strings, handler table, accent table, tty port, dead-key state, and SysRq state. Handler tables map keyboard symbol types to `k_self`, `k_fn`, `k_spec`, `k_dead`, or ignore paths.

## Control Flow
`kbd_alloc()` deep-copies global EBCDIC maps and function strings. `kbd_keycode()` selects the keymap by keycode range, decodes `KTYP/KVAL`, handles SysRq prefix rules when enabled, dispatches to type handlers, or emits Unicode keysyms as UTF-8. `kbd_ioctl()` routes keymap, function-string, and diacritic get/set operations, enforcing tty ownership or `CAP_SYS_TTY_CONFIG`.

## Dependencies
Depends on Linux keyboard, consolemap, tty flip buffer, user-copy, capability, and SysRq APIs plus generated EBCDIC keymap globals declared in `keyboard.h`.

## Integration Points
Console drivers allocate `kbd_data`, assign `port`, feed keycodes through `kbd_keycode()`, and expose `kbd_ioctl()` from their tty ioctl path.

## Risks
The permission check is documented as racy. Keymap indexes and user-provided table/function data require careful bounds checks. Dead-key and SysRq state are per keyboard object but not internally locked.

## Test/Build Signals
Compile coverage requires generated EBCDIC map symbols. Runtime signals include correct tty input, ioctl compatibility with VT keyboard tools, SysRq behavior, and no memory leaks across alloc/free.
