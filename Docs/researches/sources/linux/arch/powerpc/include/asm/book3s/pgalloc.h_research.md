# Research: sources/linux/arch/powerpc/include/asm/book3s/pgalloc.h

## Purpose
Small dispatcher header that exposes the Book3S page-table allocation API and chooses the 32-bit or 64-bit implementation.

## Important APIs/Data Structures
It declares `tlb_remove_table(struct mmu_gather *, void *)` and then includes either `book3s/64/pgalloc.h` or `book3s/32/pgalloc.h` based on `CONFIG_PPC64`.

## Control Flow
There is no runtime logic; compile-time configuration selects the correct lower-level implementation header.

## Dependencies
Depends on generic MM types and the existence of both Book3S-specific backend headers. `tlb_remove_table()` is the common contract shared by those backends.

## Integration Points
Serves as the architecture-generic include path for Book3S page-table alloc/free helpers. Generic or common PowerPC code can include this wrapper without spelling the word-size-specific path.

## Risks
The main risk is configuration drift where one backend changes its contract and the wrapper’s shared declaration no longer matches. Because it hides the backend choice, debugging can require checking the active config carefully.

## Test/Build Signals
Build signal is successful inclusion under both PPC32 and PPC64 Book3S builds. There is no direct runtime behavior beyond the backend selected.
