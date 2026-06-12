# Research: sources/libunwind/src/x86/unwind_i.h

## Purpose
This architecture-private header centralizes `x86` libunwind type aliases, exported helper declarations, and symbol-name indirections used across the target backend.

## Important APIs/Data Structures
Direct includes: `stdint.h`, `libunwind-x86.h`, and `libunwind_i.h`. Notable macros: `unwind_i_h`, `EAX`, `ECX`, `EDX`, `EBX`, `ESP`, `EBP`, and `ESI`. Key data structures visible here: `struct cursor`, `dwarf_loc_t`, `unw_cursor_t`, `unw_addr_space_t`, and `ucontext_t`.

## Control Flow
Most logic here is compile-time: macros, declarations, and inline helpers shape how sibling source files bind symbols and interpret target state.

## Dependencies
Source-level dependencies are `stdint.h`, `libunwind-x86.h`, and `libunwind_i.h`. It depends on the internal DWARF engine for register locations, CFA/IP tracking, or state application. It also depends on core libunwind cursor and accessor APIs. OS ABI structures and signal machinery are part of the contract.

## Integration Points
Signal and context structures tie the code to kernel or libc ABI layouts.

## Risks
Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly.

## Test/Build Signals
There are no inline tests here; confidence comes from successful compilation and from higher-level unwind/setjmp/exception tests reaching this backend.
