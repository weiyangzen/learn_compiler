# Research: sources/libunwind/src/coredump/_UPT_elf.c

## Purpose
Creates a coredump-library-private instantiation of the generic ELF helper implementation so `libunwind-coredump` does not need to link against the main libunwind ELF objects.

## Important APIs/Data Structures
There are no new functions defined textually here; the file includes `../elfxx.c` after defining the compilation environment through `libunwind_i.h`.

## Control Flow
Build-time inclusion is the whole mechanism. The generic ELF code is compiled into this library as a separate copy.

## Dependencies
Depends directly on `libunwind_i.h` and indirectly on all dependencies pulled in by `elfxx.c`.

## Integration Points
This file is what lets coredump code call `elf_w(...)` helpers without introducing a cross-library ELF dependency on the main libunwind build.

## Risks
Because it duplicates generic ELF code by inclusion, fixes in `elfxx.c` affect multiple compiled copies. Any mismatch in preprocessor context can create subtle behavior divergence.

## Test/Build Signals
A successful coredump-library link is the primary signal. Functional coverage overlaps with symbol lookup and debuglink handling performed from coredump unwinding paths.
