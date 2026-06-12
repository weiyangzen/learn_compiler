# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/format.h

## Purpose

`format.h` declares the core data structures and parser interface for Fortran FORMAT processing used by formatted I/O statements.

## Important APIs/Data Structures

- `EditingFlags` encodes blank-zero, decimal-comma, sign-plus, and leading-zero-suppression modes.
- `MutableModes` stores active formatting modes including rounding, padding, delimiter, scale, namelist, and non-advancing state.
- `DataEdit` represents one parsed edit descriptor, including list-directed sentinel descriptors and DT defined-I/O metadata.
- `FormatControl<CONTEXT>` owns parsing state, repetition stack, and public `GetNextDataEdit`/`Finish` APIs.

## Control Flow

I/O statement code constructs `FormatControl` with a format string or descriptor, then repeatedly asks for the next `DataEdit` as data items are transferred. Control descriptors are applied during parsing, and `Finish` handles remaining record/literal effects after the item list ends.

## Dependencies

It depends on execution environment defaults, I/O error codes, Fortran constants, optional support, decimal rounding, and freestanding tool attributes. The implementation is provided by `format-implementation.h`.

## Integration Points

Formatted internal, external, and child I/O states embed `FormatControl`. Numeric, character, logical, list-directed, namelist, and defined I/O transfer routines consume `DataEdit` values.

## Risks

The parser stores stack entries in a trailing fixed array and can be size-sensitive when allocated in caller-provided stack space. DataEdit limits for `DT'iotype'` and `v_list` are fixed. Mutable modes must be copied at the right time for each edit.

## Test/Build Signals

Tests should validate parsing of all standard edit descriptors, mode transitions, repeat handling, list-directed sentinels, DT metadata limits, stack-height sizing through `GetNeededSize`, and malformed-format diagnostics.
