# Research: sources/libunwind/include/remote/freebsd-elf32.h

## Purpose
This header vendors FreeBSD-derived 32-bit ELF type definitions for environments where system ELF headers are unavailable or unsuitable. It gives libunwind’s remote readers a complete 32-bit ELF layout vocabulary independent of the host OS.

## Important APIs/Data Structures
- Scalar ELF typedefs like `Elf32_Addr`, `Elf32_Off`, `Elf32_Word`, `Elf32_Sword`, `Elf32_Size`.
- Core structures: `Elf32_Ehdr`, `Elf32_Shdr`, `Elf32_Phdr`, `Elf32_Dyn`, `Elf32_Rel`, `Elf32_Rela`, `Elf32_Move`, `Elf32_Cap`, `Elf32_Sym`, and versioning structs.
- Field macros: `ELF32_R_SYM`, `ELF32_R_TYPE`, `ELF32_R_INFO`, `ELF32_M_*`, `ELF32_ST_*`.

## Control Flow
- No executable control flow; it is a structural schema header for parsing 32-bit ELF files and in-memory images.

## Dependencies
- Includes `freebsd-elf_common.h`.
- Used through `remote/elf.h`.

## Integration Points
- Important for Windows remote builds and any remote parser that must read 32-bit target ELF images regardless of host platform.
- Complements `remote/freebsd-elf64.h` to cover both ELF classes.

## Risks
- As a vendored copy, it can drift from modern ELF ecosystem expectations or platform-specific extensions.
- Parser correctness depends on downstream code using these structures with the right endianness and alignment assumptions.

## Test/Build Signals
- Signals are indirect: successful compilation of remote parsers and correct interpretation of 32-bit ELF targets at runtime.
- Type/field mismatches would usually surface only in remote unwind failures.
