# Research: sources/libunwind/src/tilegx/Gget_save_loc.c

## Purpose
This `tilegx` architecture source provides the exported unwind behavior for `Gget_save_loc.c`. It is part of the target-dependent layer that adapts libunwind's cursor, register, or stepping logic to `tilegx`.

## Important APIs/Data Structures
Exports/labels: `unw_get_save_loc`. Direct includes: `unwind_i.h`. Key data structures visible here: `struct cursor`, `dwarf_loc_t`, and `unw_cursor_t`.

## Control Flow
The function validates configuration inputs, allocates or zeroes target state, and initializes architecture-specific fields before returning the new address-space object.

## Dependencies
Source-level dependencies are `unwind_i.h`. It depends on the internal DWARF engine for register locations, CFA/IP tracking, or state application. It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Downstream callers bind to `unw_get_save_loc`. Build flags select whether the translation unit participates in local-only or full local/remote builds.

## Risks
The main risk is tight coupling to adjacent libunwind internals and target ABI details rather than standalone algorithmic complexity.

## Test/Build Signals
Conditional compilation around `UNW_LOCAL_ONLY` indicates this file is exercised through local-backend build variants.
