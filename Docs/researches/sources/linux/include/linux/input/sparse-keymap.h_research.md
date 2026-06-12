# Research: sources/linux/include/linux/input/sparse-keymap.h

## Purpose
Provides sparse scancode-to-key/switch mapping support for devices whose scancodes are not dense matrix indices.

## Important APIs/Data Structures
Key-entry types include `KE_KEY`, `KE_SW`, `KE_VSW`, `KE_IGNORE`, and terminator `KE_END`. `struct key_entry` stores type, code, keycode, and switch value. Helpers find entries, set up a keymap, and report entries/events.

Structures: `struct key_entry`.
Representative macros/constants: `KE_END`, `KE_KEY`, `KE_SW`, `KE_VSW`, `KE_IGNORE`, `KE_LAST`.
Representative prototypes/inlines: `* @type: Type of the key entry (KE_KEY, KE_SW, KE_VSW, KE_END);`; `int (*setup)(struct input_dev *, struct key_entry *));`.

## Control Flow
Driver supplies a terminated sparse table; setup installs keycode handling; interrupt paths translate raw codes to entries and report key or switch events.

## Dependencies
- No direct `#include` dependencies beyond the enclosing kernel include context are present in this header.

## Integration Points
Used by platform hotkey, laptop, and embedded input drivers with firmware-defined scancodes.

## Risks
The table must be terminated and codes must be unique. `KE_VSW` requires a runtime value, so callers must report it correctly.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For input headers, useful runtime signals are correct evdev capability bits, key/axis ranges, and suspend/resume or wakeup behavior on affected drivers.
