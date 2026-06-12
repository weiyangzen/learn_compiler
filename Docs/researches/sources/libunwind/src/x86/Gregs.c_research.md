# Research: sources/libunwind/src/x86/Gregs.c

## Purpose
This `x86` architecture source provides the exported unwind behavior for `Gregs.c`. It is part of the target-dependent layer that adapts libunwind's cursor, register, or stepping logic to `x86`.

## Important APIs/Data Structures
Exports/labels: `x86_scratch_loc`, `tdep_access_reg`, and `tdep_access_fpreg`. Direct includes: `offsets.h`, and `unwind_i.h`. Key data structures visible here: `struct cursor`, `dwarf_loc_t`, and `sigcontext`.

## Control Flow
The implementation centers on register-location dispatch: it selects the right saved location or scratch slot for a requested register, then reads or writes through DWARF accessors.

## Dependencies
Source-level dependencies are `offsets.h`, and `unwind_i.h`. It depends on the internal DWARF engine for register locations, CFA/IP tracking, or state application. It also depends on core libunwind cursor and accessor APIs. OS ABI structures and signal machinery are part of the contract.

## Integration Points
Downstream callers bind to `x86_scratch_loc`, `tdep_access_reg`, and `tdep_access_fpreg`. Signal and context structures tie the code to kernel or libc ABI layouts.

## Risks
Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly.

## Test/Build Signals
Embedded `Debug(...)` traces provide runtime diagnostics when unwind behavior is validated manually.
