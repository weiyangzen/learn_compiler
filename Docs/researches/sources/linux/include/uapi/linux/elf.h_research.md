# Research: sources/linux/include/uapi/linux/elf.h

## Purpose
This header defines the Linux UAPI representation of ELF file metadata, including scalar types, program headers, dynamic entries, symbols, relocations, file headers, section headers, note types, GNU properties, and version-definition records.

## Important APIs/data structures
The file defines `Elf32_*` and `Elf64_*` scalar typedefs, program header type constants (`PT_LOAD`, `PT_DYNAMIC`, `PT_INTERP`, `PT_TLS`, GNU extensions, processor and OS ranges), ELF object types, dynamic table tags, symbol binding and type helpers, relocation helpers, and section type/flag/index constants.

Core structures include `Elf32_Dyn`, `Elf64_Dyn`, relocation records, symbol records, `Elf32_Ehdr`, `Elf64_Ehdr`, `Elf32_Phdr`, `Elf64_Phdr`, `Elf32_Shdr`, `Elf64_Shdr`, and note headers. The note namespace defines common core notes and many architecture register-set notes for ptrace and core dumps, including x86, PowerPC, s390, ARM, RISC-V, LoongArch, MIPS, ARC, and vmcore device dump notes.

## Control flow
ELF readers validate `e_ident` magic, class, data encoding, version, and OS ABI, then walk program headers for loading or section headers for analysis. Dynamic linkers inspect `DT_*` entries, relocation records, and symbols. Core dump readers walk note headers and interpret note types by owner name and architecture.

## Dependencies
The header includes `linux/types.h` and relies on Linux fixed-width UAPI integer types. It is complemented by `elf-em.h` for `e_machine` constants and by architecture-specific headers for note payload layouts.

## Integration points
This ABI is central to executable loading, dynamic linking, core dumps, ptrace register sets, module tooling, crash dump tooling, and binary analysis utilities. The same definitions are consumed by FDPIC support through `elf-fdpic.h`.

## Risks
ELF has many variable-length tables and offset/count fields, so parsers must bounds-check every table walk. Some constants are Linux-specific or architecture-specific and not universal ELF standard values. Note payload sizes can grow, particularly `NT_SIGINFO`, so consumers must not assume fixed descriptor sizes beyond the note header.

## Test/build signals
Build checks should verify structure sizes and offsets for 32-bit and 64-bit ELF records. Parser tests should cover valid and truncated files, both endian encodings, extended program header counts such as `PN_XNUM`, core notes, GNU properties, dynamic tags, relocations, and symbol table helpers.
