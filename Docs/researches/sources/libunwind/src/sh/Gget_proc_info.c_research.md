# Research: sources/libunwind/src/sh/Gget_proc_info.c

## Purpose
This `sh` architecture source provides the exported unwind behavior for `Gget_proc_info.c`. It is part of the target-dependent layer that adapts libunwind's cursor, register, or stepping logic to `sh`.

## Important APIs/Data Structures
Exports/labels: `unw_get_proc_info`. Direct includes: `unwind_i.h`. Key data structures visible here: `struct cursor`, and `unw_cursor_t`.

## Control Flow
The file is small and direct; most of its meaningful control flow comes from delegating into shared libunwind or target-specific helpers named in this translation unit.

## Dependencies
Source-level dependencies are `unwind_i.h`. It depends on the internal DWARF engine for register locations, CFA/IP tracking, or state application. It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Downstream callers bind to `unw_get_proc_info`. Exception-handling integration happens through per-frame procedure info and personality handlers.

## Risks
The main risk is tight coupling to adjacent libunwind internals and target ABI details rather than standalone algorithmic complexity.

## Test/Build Signals
There are no inline tests here; confidence comes from successful compilation and from higher-level unwind/setjmp/exception tests reaching this backend.
