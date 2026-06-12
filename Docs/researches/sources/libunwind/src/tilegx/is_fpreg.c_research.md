# Research: sources/libunwind/src/tilegx/is_fpreg.c

## Purpose
This file contributes support code for libunwind's documented subset around `sources/libunwind/src/tilegx/is_fpreg.c`.

## Important APIs/Data Structures
Exports/labels: `unw_is_fpreg`. Direct includes: `libunwind_i.h`.

## Control Flow
The logic is a range test over target register-number enums so callers can distinguish floating-point state from general-purpose registers.

## Dependencies
Source-level dependencies are `libunwind_i.h`. It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Downstream callers bind to `unw_is_fpreg`.

## Risks
The main risk is tight coupling to adjacent libunwind internals and target ABI details rather than standalone algorithmic complexity.

## Test/Build Signals
There are no inline tests here; confidence comes from successful compilation and from higher-level unwind/setjmp/exception tests reaching this backend.
