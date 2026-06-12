# Research: sources/linux/drivers/s390/char/defkeymap.c

## Purpose
`defkeymap.c` provides the default EBCDIC keyboard maps and function-key strings for s390 terminal keyboard handling. It is generated from `defkeymap.map` and should be treated as data, not hand-maintained logic.

## Important APIs/Data Structures
Exported data includes `ebc_plain_map`, `ebc_key_maps`, `ebc_keymap_count`, `ebc_func_buf`, `ebc_funcbufptr`, `ebc_funcbufsize`, `ebc_funcbufleft`, `ebc_func_table`, `ebc_accent_table`, and `ebc_accent_table_size`. Static maps include shifted, control, and shift-control key maps.

The values are Linux keyboard table encodings for normal characters, function strings, accents, and control translations.

## Control Flow
There is no executable control flow. Keyboard consumers index the key-map arrays according to modifier state and translate EBCDIC terminal key input into Linux tty/key semantics. Function-key entries point into `ebc_func_buf`, which stores default escape sequences.

## Dependencies
The file depends on Linux keyboard, KD, keyboard-kernel, and diacritic types, plus the local `keyboard.h` contract. It is built unconditionally by the s390 character Makefile because shared keyboard support needs default maps.

## Integration Points
`con3270.c` and the s390 keyboard layer consume this data to translate 3270 terminal input. The accent table overlaps user-visible control behavior by mapping caret combinations such as `^c`, `^d`, and `^z`.

## Risks
The file is generated and explicitly says not to edit it; manual changes will be overwritten and can desynchronize from `defkeymap.map`. Incorrect map entries affect terminal input globally. Function string offsets are positional pointers into one buffer, so changing buffer contents without updating offsets breaks function keys.

## Test/Build Signals
Build signals include successful compilation of the s390 keyboard users. Runtime validation should cover plain, shifted, control, shift-control, function-key, and accent/control translations on a 3270 keyboard path.
