# Research: sources/libunwind/src/x86_64/Gglobal.c

## Purpose
This `x86_64` architecture source provides the exported unwind behavior for `Gglobal.c`. It is part of the target-dependent layer that adapts libunwind's cursor, register, or stepping logic to `x86_64`.

## Important APIs/Data Structures
Exports/labels: `tdep_init`. Direct includes: `config.h`, `unwind_i.h`, `dwarf_i.h`, and `stdatomic.h`.

## Control Flow
The file is small and direct; most of its meaningful control flow comes from delegating into shared libunwind or target-specific helpers named in this translation unit.

## Dependencies
Source-level dependencies are `config.h`, `unwind_i.h`, `dwarf_i.h`, and `stdatomic.h`. It depends on the internal DWARF engine for register locations, CFA/IP tracking, or state application. It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Downstream callers bind to `tdep_init`.

## Risks
The main risk is tight coupling to adjacent libunwind internals and target ABI details rather than standalone algorithmic complexity.

## Test/Build Signals
There are no inline tests here; confidence comes from successful compilation and from higher-level unwind/setjmp/exception tests reaching this backend.
