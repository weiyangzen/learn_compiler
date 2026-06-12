# Research: sources/libunwind/src/tilegx/Ginit_local.c

## Purpose
This `tilegx` architecture source provides the exported unwind behavior for `Ginit_local.c`. It is part of the target-dependent layer that adapts libunwind's cursor, register, or stepping logic to `tilegx`.

## Important APIs/Data Structures
Exports/labels: `unw_init_local`, `unw_init_local_common`, and `unw_init_local2`. Direct includes: `unwind_i.h`, and `init.h`. Key data structures visible here: `struct cursor`, `unw_cursor_t`, and `ucontext_t`.

## Control Flow
The function validates configuration inputs, allocates or zeroes target state, and initializes architecture-specific fields before returning the new address-space object.

## Dependencies
Source-level dependencies are `unwind_i.h`, and `init.h`. It also depends on core libunwind cursor and accessor APIs. OS ABI structures and signal machinery are part of the contract.

## Integration Points
Downstream callers bind to `unw_init_local`, `unw_init_local_common`, and `unw_init_local2`. Signal and context structures tie the code to kernel or libc ABI layouts.

## Risks
Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly.

## Test/Build Signals
Embedded `Debug(...)` traces provide runtime diagnostics when unwind behavior is validated manually.
