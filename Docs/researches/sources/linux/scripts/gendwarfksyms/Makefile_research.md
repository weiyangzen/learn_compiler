# Research: sources/linux/scripts/gendwarfksyms/Makefile

## Purpose
This Makefile declares the host build for the `gendwarfksyms` utility, which generates symbol versions from DWARF type information.

## Important APIs/Data Structures
It defines `hostprogs-always-y += gendwarfksyms`, lists object files in `gendwarfksyms-objs`, and sets `HOSTLDLIBS_gendwarfksyms := -ldw -lelf -lz`.

## Control Flow
Kbuild reads these variables to compile the listed C files into host objects, link them into the `gendwarfksyms` host program, and link against libdw, libelf, and zlib.

## Dependencies
The build depends on host libraries `libdw`, `libelf`, and `zlib`, and on source files `gendwarfksyms.c`, `cache.c`, `die.c`, `dwarf.c`, `kabi.c`, `symbols.c`, and `types.c`.

## Integration Points
The Makefile is the build entry for all `gendwarfksyms` implementation files in this directory.

## Risks
Missing host development libraries will break the build. Any new implementation file must be added to `gendwarfksyms-objs` or it will not link.

## Test/Build Signals
The primary signal is a successful host build of `scripts/gendwarfksyms/gendwarfksyms` with all required libraries resolved.
