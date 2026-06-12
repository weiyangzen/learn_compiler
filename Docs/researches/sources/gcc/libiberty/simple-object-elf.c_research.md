# Research: sources/gcc/libiberty/simple-object-elf.c

## Purpose
This file implements the most feature-rich `simple-object` backend: ELF object recognition, section enumeration, attribute capture/merge, object synthesis, and selective LTO debug section copying with relocation/group/symbol-table rewriting.

## Important APIs and Data Structures
The file defines external ELF headers for 32-bit and 64-bit variants:
- `Elf32_External_Ehdr`, `Elf64_External_Ehdr`
- `Elf32_External_Phdr`, `Elf64_External_Phdr`
- `Elf32_External_Shdr`, `Elf64_External_Shdr`
- `Elf32_External_Sym`, `Elf64_External_Sym`

Abstraction layer:
- `struct elf_type_functions` packages endian/word-size-specific fetch/store callbacks.
- Predefined instances handle big/little 32-bit and, when enabled, big/little 64-bit ELF.

Backend-private state:
- `struct simple_object_elf_read`
- `struct simple_object_elf_attributes`
- `struct simple_object_elf_write` with preserved source section headers in `shdrs`

Primary backend functions:
- `simple_object_elf_match`
- `simple_object_elf_find_sections`
- `simple_object_elf_fetch_attributes`
- `simple_object_elf_attributes_merge`
- `simple_object_elf_start_write`
- `simple_object_elf_write_to_file`
- `simple_object_elf_copy_lto_debug_sections`

## Control Flow
Match path:
- Verify ELF magic, version, data encoding, and class.
- Select a type-function table based on endianness and 32/64-bit class.
- Read the full ELF header and extract machine, flags, section-header offset/count, and string-table index.
- Handle extended section numbering (`shnum == 0`, `SHN_XINDEX`) by consulting section header 0 and compensating for an old binutils large-section-index quirk.

Section enumeration:
- Read all section headers except section 0.
- Load `.shstrtab`.
- For each section, decode its name offset, then callback with file offset and size.

Write path:
- `simple_object_elf_write_ehdr` computes the future section count and emits an ET_REL header.
- `simple_object_elf_write_to_file` writes a dummy section header, one header per user section, a `.shstrtab` header, aligned section payloads, then the string table data.
- If `eow->shdrs` is populated, preserved source section metadata such as type, flags, link, info, and entry size are carried into the new object.

LTO debug copy path:
- Read source section headers and names.
- Call a name-filter callback to choose preserved sections and possible renamed outputs.
- Force-keep dependent sections such as groups, relocations, symbol tables, and string tables.
- Build an old-to-new section-number map.
- Copy section payloads while rewriting:
  - symbol table section references
  - group membership lists
  - extended section-index tables
  - flags such as `SHF_EXCLUDE` and `.note.GNU-stack` executability
- Replace discarded symbols with hidden weak undefined symbols or sanitized local symbols to keep the resulting debug object linkable.

## Dependencies
- Includes `config.h`, `libiberty.h`, `simple-object.h`, and `simple-object-common.h`.
- Uses build-time `UNSIGNED_64BIT_TYPE` to enable 64-bit ELF support.
- Uses `ENOTSUP` compatibility fallback and standard libc allocation/string functions.

## Integration Points
- Registered as `simple_object_elf_functions`, including the only non-NULL `copy_lto_debug_sections` hook in this work item.
- The common layer's `simple_object_copy_lto_debug_sections` relies on this backend to produce debug-only companion objects from ELF inputs.
- Attribute merge logic allows cross-file aggregation as long as class/data encoding match, with special-case SPARC/SPARC32PLUS compatibility.

## Risks
- This backend rewrites symbol and section metadata in place, so subtle ELF invariants matter. The code explicitly handles `SHT_GROUP`, `SHT_REL[A]`, `SHT_SYMTAB`, and `SHT_SYMTAB_SHNDX`, which are common failure points.
- Memory use can be high because copied sections are fully read into memory before being appended to the destination object.
- Large-section and extended-index handling is complicated and includes historical binutils-quirk compensation, which increases compatibility but also complexity.
- Discarding or rewriting symbols incorrectly would break fat LTO debug objects later in the link; the code contains substantial repair logic to reduce that risk.

## Test and Build Signals
- Strong build gating exists around 64-bit support and endianness-specific helper tables.
- The file contains many explicit format-validation errors such as invalid `shstrndx`, out-of-range names, and unsupported class/data combinations.
- Presence of advanced section-copy logic is a signal that this backend is used in real toolchain workflows, especially LTO/fat-object debugging.
