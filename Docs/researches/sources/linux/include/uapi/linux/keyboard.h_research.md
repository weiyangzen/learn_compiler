# Research: sources/linux/include/uapi/linux/keyboard.h

## Purpose
`keyboard.h` defines Linux virtual-console key symbol encodings, modifier group IDs, key type IDs, key-construction macros, and named key constants used by keymap and console keyboard tooling.

## Important APIs/Data Structures
The key representation is built with `K(t, v)`, decoded by `KTYP(x)` and `KVAL(x)`. Modifier groups include shift, alt, altgr, left/right shift/control, and caps-shift. Key types include Latin, function, special, keypad, dead, console, cursor, shift, meta, ASCII, lock, letter, sticky lock, braille, and CSI. The header defines large families of constants for function keys, special keys, keypad keys, dead keys, cursor keys, ASCII/hex composition, lock variants, braille dots, and CSI sequence keys.

## Control Flow
Keyboard layout tools construct or decode keymap entries with the `K()` encoding and pass them through console keyboard ioctls declared in `kd.h`. The console keyboard layer interprets the type and value to produce characters, escape sequences, actions, modifiers, or locks.

## Dependencies
The header includes `<linux/wait.h>` but does not declare wait queues itself in this UAPI subset.

## Integration Points
It integrates with virtual console keymaps, `loadkeys`/`dumpkeys` style tooling, `KDGKBENT`/`KDSKBENT` ioctls from `kd.h`, braille console input, dead-key composition, and CSI escape sequence generation.

## Risks
Key encodings are numeric ABI values, so layout tools must not renumber or reinterpret type/value pairs. Some synonyms and historical names exist for compatibility. The large function-key range and dynamic keymap markers need careful handling in table bounds.

## Test/Build Signals
Build checks should compile keymap tools using `K`, `KTYP`, and `KVAL`. Runtime tests should dump and restore a keymap on a virtual console, verify selected modifier/dead/function keys, and avoid destructive changes outside an isolated console.
