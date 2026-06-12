# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/connection.h

## Purpose

`connection.h` defines shared Fortran I/O connection attributes and mutable connection state for internal and external units. It centralizes record positioning, access modes, encoding decisions, and EOF/endfile state.

## Important APIs/Data Structures

- Enums `Direction`, `Access`, and structs `ConnectionAttributes` and `ConnectionState`.
- `ConnectionAttributes` stores access mode, formatted/unformatted state, UTF-8 mode, internal character kind, and `OPEN(RECL=)`.
- `ConnectionState` adds record length, current record number, byte positions, tab limit, endfile record, mutable modes, and flags.
- `SavedPosition` captures and restores an input stream position unless canceled.

## Control Flow

I/O statement code queries whether a connection is at or after EOF, computes remaining record space, decides when output must advance, and updates absolute or relative byte positions. `BeginRecord` resets per-record counters and `EffectiveRecordLength` applies explicit `RECL=` truncation for input.

## Dependencies

It depends on `format.h` for `MutableModes`, Flang optional support, and the global execution environment for list-directed line length defaults.

## Integration Points

Internal units, external file units, and I/O statement states inherit or reference `ConnectionState`. Formatting, encoding, list-directed I/O, and non-advancing I/O all rely on these fields.

## Risks

All positions are bytes, not characters; UTF-8 and wide internal I/O must convert carefully. EOF/endfile state and non-advancing tab limits are easy to mishandle across record transitions.

## Test/Build Signals

Tests should cover sequential, direct, and stream access; formatted stream newline handling; UTF-8 positioning; `RECL=` limits; endfile/rewind/backspace transitions; and non-advancing tab limits.
