# Research: sources/libunwind/src/tilegx/init.h

## Purpose
This header seeds a target cursor from the live register set on `tilegx`, establishing the initial register locations, CFA, IP, and signal-frame bookkeeping.

## Important APIs/Data Structures
Exports/labels: `common_init`. Direct includes: `unwind_i.h`. Key data structures visible here: `struct cursor`.

## Control Flow
The implementation centers on register-location dispatch: it selects the right saved location or scratch slot for a requested register, then reads or writes through DWARF accessors.

## Dependencies
Source-level dependencies are `unwind_i.h`. It depends on the internal DWARF engine for register locations, CFA/IP tracking, or state application.

## Integration Points
Downstream callers bind to `common_init`.

## Risks
The main risk is tight coupling to adjacent libunwind internals and target ABI details rather than standalone algorithmic complexity.

## Test/Build Signals
There are no inline tests here; confidence comes from successful compilation and from higher-level unwind/setjmp/exception tests reaching this backend.
