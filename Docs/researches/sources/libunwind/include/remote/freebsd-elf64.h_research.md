# Research: sources/libunwind/include/remote/freebsd-elf64.h

## Purpose
This header vendors FreeBSD-derived 64-bit ELF type definitions for portability-oriented remote parsing. It provides libunwind with a host-independent description of 64-bit ELF metadata when native system headers are not used.

## Important APIs/Data Structures
- Scalar typedefs like `Elf64_Addr`, `Elf64_Off`, `Elf64_Word`, `Elf64_Xword`, `Elf64_Sxword`, `Elf64_Size`.
- Core structures: `Elf64_Ehdr`, `Elf64_Shdr`, `Elf64_Phdr`, `Elf64_Dyn`, `Elf64_Rel`, `Elf64_Rela`, `Elf64_Move`, `Elf64_Cap`, `Elf64_Sym`, and versioning structs.
- Field macros: `ELF64_R_SYM`, `ELF64_R_TYPE`, `ELF64_R_INFO`, `ELF64_R_TYPE_*`, `ELF64_M_*`, `ELF64_ST_*`.

## Control Flow
- No runtime flow exists in the header itself; it defines the binary schema consumed by remote parsers.

## Dependencies
- Includes `freebsd-elf_common.h`.
- Aggregated via `remote/elf.h`.

## Integration Points
- Used by Windows/remote build paths and any target reader that must inspect 64-bit ELF images from a non-ELF host environment.
- Works alongside the remote endian compatibility layer and remote memory fetch helpers.

## Risks
- Vendored ELF definitions must stay synchronized enough with consumer expectations to avoid parsing drift.
- Correct use still depends on downstream code choosing the right ELF class and byte order.

## Test/Build Signals
- Signals are indirect through successful remote-unwind parsing of 64-bit binaries and compile success of the Windows/remote code paths.
- Structure/layout bugs would tend to surface as runtime metadata interpretation failures.
