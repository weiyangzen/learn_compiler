# Research: sources/libunwind/src/sh/unwind_i.h

## Purpose
This architecture-private header centralizes `sh` libunwind type aliases, exported helper declarations, and symbol-name indirections used across the target backend.

## Important APIs/Data Structures
Direct includes: `libunwind-sh.h`, and `libunwind_i.h`. Notable macros: `unwind_i_h`, `sh_lock`, `sh_local_resume`, and `sh_local_addr_space_init`. Key data structures visible here: `unw_cursor_t`, and `unw_addr_space_t`.

## Control Flow
Most logic here is compile-time: macros, declarations, and inline helpers shape how sibling source files bind symbols and interpret target state.

## Dependencies
Source-level dependencies are `libunwind-sh.h`, and `libunwind_i.h`. It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Integration is mostly through normal compilation into the libunwind target backend.

## Risks
The main risk is tight coupling to adjacent libunwind internals and target ABI details rather than standalone algorithmic complexity.

## Test/Build Signals
There are no inline tests here; confidence comes from successful compilation and from higher-level unwind/setjmp/exception tests reaching this backend.
