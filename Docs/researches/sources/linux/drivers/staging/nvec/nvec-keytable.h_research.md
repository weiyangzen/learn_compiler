# Research: sources/linux/drivers/staging/nvec/nvec-keytable.h

## Purpose
Provides the keyboard scan-code translation tables used by the NVEC keyboard driver.

## Important APIs/Data Structures
`code_tab_102us[]` maps normal 102-key US scan codes to Linux `KEY_*` codes. `extcode_tab_us102[]` maps extended codes. `code_tabs[]` indexes the two tables by NVEC event-size encoding.

## Control Flow
There is no executable control flow. `nvec_kbd.c` copies both tables into an input-device keycode array and uses `code_tabs[_size][code]` to translate EC keyboard events.

## Dependencies
Requires Linux input key-code definitions from the including translation unit.

## Integration Points
Included directly by `nvec_kbd.c`; the resulting key map is exposed through the input subsystem.

## Risks
Tables are static and board-layout specific. Several entries are zero for unsupported keys; unexpected EC codes can translate to no key. Because the header defines storage rather than declarations, it should only be included by one C file.

## Test/Build Signals
Keyboard probe should expose keycodes for the table entries, with common alphanumeric keys, modifiers, arrows, power, volume, and keypad keys reporting expected evdev codes.
