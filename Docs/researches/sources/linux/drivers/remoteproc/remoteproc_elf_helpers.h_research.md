# Research: sources/linux/drivers/remoteproc/remoteproc_elf_helpers.h

## Purpose
This header provides class-independent ELF32/ELF64 helper accessors used by the remoteproc ELF loader and coredump generator. It centralizes field reads/writes and structure-size selection so the C files can operate on firmware and generated dumps without duplicating ELF32/ELF64 branches.

## Important APIs/Data Structures
Key helpers include `fw_elf_get_class()`, `elf_hdr_init_ident()`, generated `elf_hdr_get_*`/`elf_hdr_set_*`, `elf_phdr_get_*`/`elf_phdr_set_*`, `elf_shdr_get_*`/`elf_shdr_set_*`, `elf_size_of_hdr()`, `elf_size_of_phdr()`, `elf_size_of_shdr()`, and `elf_strtbl_add()`. The macros expand over Linux `struct elf32_hdr`, `struct elf64_hdr`, program headers, and section headers.

## Control Flow
Callers first determine the class with `fw_elf_get_class()` or a configured coredump class. Accessors then branch on `ELFCLASS32` versus other class and read or write the corresponding struct field. `elf_hdr_init_ident()` writes common ELF identity fields for generated core dumps. `elf_strtbl_add()` locates the section string table through the section-header string index, copies a name at the current index, advances the optional index pointer, and returns the old offset.

## Dependencies
This header depends on Linux ELF definitions, firmware objects, basic types, and string/memory helpers included by callers. It is consumed directly by `remoteproc_elf_loader.c` and `remoteproc_coredump.c`.

## Integration Points
The ELF loader uses the getters for sanity checks, program-header loading, resource-table discovery, and loaded resource-table lookup. The coredump path uses setters to synthesize ELF core headers, program headers, section headers, and string-table names.

## Risks
The generated accessors assume the caller has already validated that the file is at least large enough for the accessed ELF class and target structure. For coredump generation, setters cast values into ELF32 fields when class is 32-bit, so callers must avoid silently overflowing important metadata. `elf_strtbl_add()` uses `strcpy()` into a caller-allocated table and depends on accurate precomputed string-table size.

## Test/Build Signals
This is header-only. Build failures would usually appear as missing generated helper names or type mismatches in ELF loader/coredump code. Runtime validation indirectly comes from successfully loading ELF32/ELF64 firmware and producing devcoredump ELF headers that userspace tools can parse.
