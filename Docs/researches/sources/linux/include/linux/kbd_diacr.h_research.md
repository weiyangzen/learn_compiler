# Research: sources/linux/include/linux/kbd_diacr.h

## Purpose
`kbd_diacr.h` exposes the keyboard accent/diacritic table used by console keyboard translation.

## Important APIs and Data Structures
It declares `accent_table[]` as an array of `struct kbdiacruc` and `accent_table_size` as the active table size.

## Control Flow
There is no executable control flow in this header. Console keyboard code reads the global table when translating dead keys and combining characters.

## Dependencies
It depends on `linux/kd.h` for `struct kbdiacruc`.

## Integration Points
The virtual terminal keyboard implementation and keymap loading logic use these declarations to handle accent composition.

## Risks
The globals are externally defined; mismatched table size and content would cause incorrect lookup or missed accent composition. Callers must treat the table size as authoritative.

## Test/Build Signals
Build coverage comes from VT keyboard code. Runtime signals include correct dead-key and Unicode accent composition in console keymap tests.
