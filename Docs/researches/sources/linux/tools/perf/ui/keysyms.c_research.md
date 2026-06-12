# Research: sources/linux/tools/perf/ui/keysyms.c

## Purpose
Formats internal key codes into user-readable names for help and unhandled-hotkey messages.

## Important APIs/Data Structures
Exports `key_name(int key, char *bf, size_t size)`. It consumes key constants from `keysyms.h` and SLang function-key ranges.

## Control Flow
Printable keys are rendered as single characters, control keys as `Ctrl+X`, known navigation keys by name, function keys as `F<number>`, and anything else as `Unknown (<code>)`.

## Dependencies
Depends on Linux ctype/kernel helpers and SLang key definitions through `keysyms.h`.

## Integration Points
Used by UI browser warning/help code to display keyboard input consistently across TUI screens.

## Risks
Key names are tied to SLang constants. Non-ASCII or multibyte input is treated as integer key codes, not full characters.

## Test/Build Signals
Build requires SLang key macros. Runtime signal is meaningful unhandled-hotkey text for navigation keys, function keys, control keys, and printable characters.
