# Research: sources/libunwind/src/x86/Gresume.c

## Purpose
This `x86` architecture source provides the exported unwind behavior for `Gresume.c`. It is part of the target-dependent layer that adapts libunwind's cursor, register, or stepping logic to `x86`.

## Important APIs/Data Structures
Exports/labels: `establish_machine_state`, and `unw_resume`. Direct includes: `stdlib.h`, `unwind_i.h`, and `offsets.h`. Key data structures visible here: `struct cursor`, `unw_cursor_t`, and `unw_addr_space_t`.

## Control Flow
The implementation centers on register-location dispatch: it selects the right saved location or scratch slot for a requested register, then reads or writes through DWARF accessors.

## Dependencies
Source-level dependencies are `stdlib.h`, `unwind_i.h`, and `offsets.h`. It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Downstream callers bind to `establish_machine_state`, and `unw_resume`. Resume paths hand control back to the target resume backend once the cursor has been positioned.

## Risks
Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly.

## Test/Build Signals
Embedded `Debug(...)` traces provide runtime diagnostics when unwind behavior is validated manually.
