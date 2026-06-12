# Research: sources/libunwind/src/s390x/init.h

## Purpose
This header seeds a target cursor from the live register set on `s390x`, establishing the initial register locations, CFA, IP, and signal-frame bookkeeping.

## Important APIs/Data Structures
Exports/labels: `common_init`. Direct includes: `unwind_i.h`. Key data structures visible here: `struct cursor`, and `sigcontext`.

## Control Flow
The file is unwind-step oriented: it inspects cursor state, may special-case signal frames, then delegates the main frame transition to DWARF/libunwind helpers and normalizes stop/end-of-stack conditions.

## Dependencies
Source-level dependencies are `unwind_i.h`. It depends on the internal DWARF engine for register locations, CFA/IP tracking, or state application. OS ABI structures and signal machinery are part of the contract.

## Integration Points
Downstream callers bind to `common_init`. Signal and context structures tie the code to kernel or libc ABI layouts.

## Risks
Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly.

## Test/Build Signals
There are no inline tests here; confidence comes from successful compilation and from higher-level unwind/setjmp/exception tests reaching this backend.
