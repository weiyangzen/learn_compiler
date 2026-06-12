# Research: sources/libunwind/src/hppa/Gget_save_loc.c

## Purpose
Skeleton HPPA implementation of `unw_get_save_loc()`, intended to report where a register was saved in the previous frame.

## Important APIs/Data Structures
Exports `unw_get_save_loc(unw_cursor_t *cursor, int reg, unw_save_loc_t *sloc)`.

## Control Flow
The current implementation initializes `loc` to `DWARF_NULL_LOC`, emits a `#warning FIX ME!` at build time, zeroes the output, and always reports `UNW_SLT_NONE` because no real location lookup is performed.

## Dependencies
Depends on `unwind_i.h` for location macros and `unw_save_loc_t`.

## Integration Points
This is part of the public HPPA libunwind API, but it is presently a stub rather than a full target integration.

## Risks
The main risk is false confidence: the function exists and returns success while not actually exposing save locations. Callers relying on this API for debugging or exception support will get incomplete data.

## Test/Build Signals
The build-time `#warning` is the clearest signal. Runtime behavior should be treated as intentionally incomplete until a real implementation appears.
