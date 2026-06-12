# Research: sources/libunwind/src/tilegx/Gresume.c

## Purpose
This `tilegx` architecture source provides the exported unwind behavior for `Gresume.c`. It is part of the target-dependent layer that adapts libunwind's cursor, register, or stepping logic to `tilegx`.

## Important APIs/Data Structures
Exports/labels: `tilegx_local_resume`, `establish_machine_state`, and `unw_resume`. Direct includes: `unwind_i.h`, `offsets.h`, and `ucontext.h`. Key data structures visible here: `struct cursor`, `unw_cursor_t`, `unw_addr_space_t`, and `ucontext_t`.

## Control Flow
The implementation centers on register-location dispatch: it selects the right saved location or scratch slot for a requested register, then reads or writes through DWARF accessors.

## Dependencies
Source-level dependencies are `unwind_i.h`, `offsets.h`, and `ucontext.h`. It also depends on core libunwind cursor and accessor APIs. OS ABI structures and signal machinery are part of the contract.

## Integration Points
Downstream callers bind to `tilegx_local_resume`, `establish_machine_state`, and `unw_resume`. Resume paths hand control back to the target resume backend once the cursor has been positioned. Signal and context structures tie the code to kernel or libc ABI layouts.

## Risks
Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly. Some exceptional states deliberately abort, so misuse can terminate the process rather than report a recoverable error.

## Test/Build Signals
Embedded `Debug(...)` traces provide runtime diagnostics when unwind behavior is validated manually.
