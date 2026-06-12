# Research: sources/libunwind/src/tilegx/Gstep.c

## Purpose
This `tilegx` architecture source provides the exported unwind behavior for `Gstep.c`. It is part of the target-dependent layer that adapts libunwind's cursor, register, or stepping logic to `tilegx`.

## Important APIs/Data Structures
Exports/labels: `unw_step`. Direct includes: `unwind_i.h`, and `offsets.h`. Key data structures visible here: `struct cursor`, and `unw_cursor_t`.

## Control Flow
The file is unwind-step oriented: it inspects cursor state, may special-case signal frames, then delegates the main frame transition to DWARF/libunwind helpers and normalizes stop/end-of-stack conditions.

## Dependencies
Source-level dependencies are `unwind_i.h`, and `offsets.h`. It depends on the internal DWARF engine for register locations, CFA/IP tracking, or state application. It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Downstream callers bind to `unw_step`.

## Risks
Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly. Several paths collapse detailed backend errors into stop conditions, which can hide unwind metadata bugs.

## Test/Build Signals
Embedded `Debug(...)` traces provide runtime diagnostics when unwind behavior is validated manually.
