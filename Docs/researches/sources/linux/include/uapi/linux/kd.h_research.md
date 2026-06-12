# Research: sources/linux/include/uapi/linux/kd.h

## Purpose
`kd.h` defines the legacy Linux console and keyboard-display ioctl ABI. It covers fonts, color maps, sound, LEDs, keyboard modes, keymaps, Unicode mappings, diacritic tables, keycode translation, keyboard repeat, and font operations.

## Important APIs/Data Structures
Important structures include `consolefontdesc`, `unipair`, `unimapdesc`, `unimapinit`, `kbentry`, `kbsentry`, `kbdiacr`, `kbdiacrs`, `kbdiacruc`, `kbdiacrsuc`, `kbkeycode`, `kbd_repeat`, `console_font_op`, and `console_font`. Constants define ioctl numbers such as `GIO_FONT`, `PIO_FONT`, `KDSETMODE`, `KDGKBMODE`, `KDSKBMODE`, `KDGKBENT`, `KDSKBENT`, Unicode map operations, repeat settings, and `KDFONTOP`.

## Control Flow
Console tools open a virtual console and issue ioctls to query or change display mode, font data, keyboard mode, LED state, key translation tables, Unicode mappings, or repeat behavior. Some ioctls read/write fixed arrays, while newer font operations use `console_font_op`.

## Dependencies
The header includes `<linux/types.h>` and `<linux/compiler.h>` for UAPI types and annotations.

## Integration Points
It integrates with virtual terminal drivers, console font loaders, keyboard layout tools, boot/login consoles, and compatibility utilities.

## Risks
Many ioctls are legacy and device-specific to virtual consoles. Font and keymap buffers are caller-provided and size-sensitive. Changing keyboard modes or display modes can disrupt interactive sessions, and some operations require elevated privileges.

## Test/Build Signals
Build tests should compile consumers of old and new font APIs. Runtime tests should query current mode, LED state, keyboard mode, and font metadata on a virtual console, with write tests isolated to a disposable console session.
