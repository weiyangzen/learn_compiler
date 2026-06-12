# Research: sources/libunwind/src/dwarf/Lfind_unwind_table.c

## Purpose
Builds the generic ELF-to-unwind-table conversion logic for the local configuration.

## Important APIs/Data Structures
Includes `<libunwind.h>` and `Gfind_unwind_table.c`, thereby exposing the local instantiation of `dwarf_find_unwind_table()`.

## Control Flow
No standalone runtime logic exists here; all behavior is inherited from the included generic implementation.

## Dependencies
Depends on `libunwind.h` and `Gfind_unwind_table.c`.

## Integration Points
This wrapper allows local or shared builds to reuse the same unwind-table population logic that remote/coredump backends rely on.

## Risks
The risk profile is mostly organizational: behavior changes are hidden behind include indirection rather than explicit code in this file.

## Test/Build Signals
Indirectly validated by any local path that maps ELF images and constructs `elf_dyn_info` unwind metadata.
