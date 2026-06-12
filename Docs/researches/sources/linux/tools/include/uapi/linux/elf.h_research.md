# Research: sources/linux/tools/include/uapi/linux/elf.h

## Purpose

`elf.h` defines Linux UAPI types and constants for parsing ELF binaries, dynamic sections, relocations, symbols, program headers, section headers, core notes, GNU properties, and version definition records.

## Important APIs and Data Structures

The header defines 32-bit and 64-bit base typedefs plus `Elf32_Ehdr`, `Elf64_Ehdr`, `Elf32_Phdr`, `Elf64_Phdr`, `Elf32_Shdr`, `Elf64_Shdr`, `Elf32_Dyn`, `Elf64_Dyn`, `Elf32_Rel`, `Elf64_Rel`, `Elf32_Rela`, `Elf64_Rela`, `Elf32_Sym`, `Elf64_Sym`, `Elf32_Nhdr`, `Elf64_Nhdr`, `Elf32_Verdef`, `Elf64_Verdef`, `Elf32_Verdaux`, and `Elf64_Verdaux`. Macros cover `PT_*`, `ET_*`, `DT_*`, `STB_*`, `STT_*`, `SHT_*`, `SHF_*`, `SHN_*`, `EI_*`, `ELFCLASS*`, `ELFDATA*`, note types, and helpers for symbol and relocation fields.

## Control Flow

ELF consumers validate `e_ident`, choose 32-bit or 64-bit layouts, locate program and section tables, then parse dynamic, relocation, symbol, note, and version records according to type fields.

## Dependencies

The header includes `<linux/types.h>` and `<linux/elf-em.h>`. Architecture and machine constants are supplied through the latter.

## Integration Points

Loaders, core dump readers, build ID extractors, debuggers, `procmap_query` build-id support, and kernel tooling depend on these exact binary layouts.

## Risks

Endianness, ELF class, extended program-header numbering (`PN_XNUM`), and architecture-specific note values must be handled carefully. The `NT_SIGINFO` comment warns that note payload sizes can grow.

## Test and Build Signals

Signals include parsing known 32-bit and 64-bit ELF files, core notes across supported architectures, relocation and symbol table round trips, and build-id extraction from note sections.
