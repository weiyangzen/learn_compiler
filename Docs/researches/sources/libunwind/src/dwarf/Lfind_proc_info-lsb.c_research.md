# Research: sources/libunwind/src/dwarf/Lfind_proc_info-lsb.c

## Purpose
Compiles the generic LSB unwind-table discovery logic into the local libunwind build.

## Important APIs/Data Structures
Includes `<libunwind.h>` and `Gfind_proc_info-lsb.c`, so it instantiates `dwarf_find_proc_info()`, `dwarf_search_unwind_table()`, and related local helpers under the local configuration.

## Control Flow
All substantive control flow comes from `Gfind_proc_info-lsb.c`; this file’s role is to make that logic part of the local library.

## Dependencies
Depends on `libunwind.h` and `Gfind_proc_info-lsb.c`.

## Integration Points
Provides the local unwind library’s proc-info discovery path for loaded ELF objects, mirroring the generic source while preserving build-specific symbol context.

## Risks
Wrapper-style inclusion can obscure the actual implementation source and make debugging symbol provenance harder.

## Test/Build Signals
Local unwinding across shared libraries and debug-frame fallback paths indirectly validate this translation unit.
