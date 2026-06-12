# Research: sources/libunwind/src/tilegx/Gregs.c

## Purpose
This `tilegx` architecture source provides the exported unwind behavior for `Gregs.c`. It is part of the target-dependent layer that adapts libunwind's cursor, register, or stepping logic to `tilegx`.

## Important APIs/Data Structures
Exports/labels: `tdep_access_reg`, and `tdep_access_fpreg`. Direct includes: `unwind_i.h`. Key data structures visible here: `struct cursor`, and `dwarf_loc_t`.

## Control Flow
The implementation centers on register-location dispatch: it selects the right saved location or scratch slot for a requested register, then reads or writes through DWARF accessors.

## Dependencies
Source-level dependencies are `unwind_i.h`. It depends on the internal DWARF engine for register locations, CFA/IP tracking, or state application. It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Downstream callers bind to `tdep_access_reg`, and `tdep_access_fpreg`.

## Risks
The main risk is tight coupling to adjacent libunwind internals and target ABI details rather than standalone algorithmic complexity.

## Test/Build Signals
Embedded `Debug(...)` traces provide runtime diagnostics when unwind behavior is validated manually.
