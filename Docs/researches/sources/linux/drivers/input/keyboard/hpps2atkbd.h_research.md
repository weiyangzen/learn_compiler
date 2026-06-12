# Research: sources/linux/drivers/input/keyboard/hpps2atkbd.h

## Purpose
Static HP PA-RISC PS/2 AT keyboard scan-code table used by the AT keyboard driver for HP workstations and laptops, with optional RDI PrecisionBook layout conflict handling.

## Important APIs and Data Structures
The file contributes a raw Set 2 scancode table as a comma-separated initializer. It defines `CONFLICT()` and temporary aliases `C_07`, `C_11`, `C_14`, `C_58`, and `C_61` to choose HP or RDI-specific keycodes based on `CONFIG_KEYBOARD_ATKBD_RDI_KEYCODES`.

## Control Flow
There is no executable control flow. Preprocessor selection chooses one of two keycode interpretations for conflicting scan-code positions, then the initializer maps normal and escaped scan-code offsets to `KEY_*` values.

## Dependencies
Depends on the including C file to provide Linux input keycode symbols and to place this initializer into the correct keymap array. The configuration symbol changes a few ambiguous mappings.

## Integration Points
Integrated by inclusion into the HP PS/2 AT keyboard path. It does not register devices or call APIs directly; its interface is the generated keycode table contents.

## Risks
Because this is an include-only initializer, table length and placement must match the including driver's expectations. The value `255` appears as a special placeholder and needs compatible interpretation by the consumer.

## Test and Build Signals
Build signals are limited to successful inclusion in the AT keyboard table. Runtime validation is keymap behavior on HP and RDI hardware, especially the five conflict aliases and escaped scan-code offsets.
