# Research: sources/libunwind/src/s390x/unwind_i.h

## Purpose
This architecture-private header centralizes `s390x` libunwind type aliases, exported helper declarations, and symbol-name indirections used across the target backend.

## Important APIs/Data Structures
Direct includes: `stdint.h`, `libunwind-s390x.h`, `libunwind_i.h`, and `sys/ucontext.h`. Notable macros: `unwind_i_h`, `s390x_lock`, `s390x_local_resume`, `s390x_local_addr_space_init`, and `setcontext`. Key data structures visible here: `unw_cursor_t`, `unw_addr_space_t`, and `ucontext_t`.

## Control Flow
Most logic here is compile-time: macros, declarations, and inline helpers shape how sibling source files bind symbols and interpret target state.

## Dependencies
Source-level dependencies are `stdint.h`, `libunwind-s390x.h`, `libunwind_i.h`, and `sys/ucontext.h`. It also depends on core libunwind cursor and accessor APIs. OS ABI structures and signal machinery are part of the contract.

## Integration Points
Signal and context structures tie the code to kernel or libc ABI layouts.

## Risks
Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly.

## Test/Build Signals
There are no inline tests here; confidence comes from successful compilation and from higher-level unwind/setjmp/exception tests reaching this backend.
