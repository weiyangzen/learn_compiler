# Research: sources/linux/tools/objtool/include/objtool/elf.h

## Purpose
Defines objtool's ELF abstraction: sections, symbols, relocations, ELF file state, creation/write helpers, lookup APIs, relocation accessors, and traversal macros.

## Important APIs/Data Structures
- `struct section` wraps `GElf_Shdr`, data, section relationships, symbol trees/lists, relocation section links, and classification flags.
- `struct symbol` stores ELF symbol metadata plus objtool analysis flags, function relationships, relocation lists, checksum data, and livepatch clone/twin links.
- `struct reloc` tracks relocation section, target symbol, and symbol-linked relocation chaining.
- `struct elf` owns libelf handle, file descriptors, hash tables, section/symbol arrays, and changed-state tracking.
- Creation APIs include `elf_create_section()`, `elf_create_symbol()`, `elf_add_data()`, and `elf_create_reloc()`.
- Lookup/iteration APIs include `find_section_by_name()`, `find_symbol_by_name()`, `find_reloc_by_dest()`, `for_each_sec()`, `for_each_sym()`, and relocation iterators.

## Control Flow
Consumers open or create an ELF, inspect sections/symbols/relocations through lookup helpers and iterators, mutate data or relocation fields using accessors that handle ELF32/ELF64 differences, mark changed sections, then write/close the file.

## Dependencies
Depends on libelf/GElf, Linux list/hash/rbtree utilities, `endianness.h`, checksum types, and architecture ELF relocation definitions from `arch/elf.h`.

## Integration Points
This header is the shared contract for objtool check, ORC generation/dump, special section parsing, livepatch diff/post-link, and warning formatting. Livepatch-specific fields (`twin`, `clone`, `included`, `changed`) are used heavily by `klp-diff.c`.

## Risks
Relocation helpers must preserve correct ELF class, endianness, and addend/symbol/type packing. Symbol and section hash/list consistency is critical for lookup correctness. Many fields are shared across independent objtool features, so adding flags or changing semantics can have broad effects.

## Test/Build Signals
Signals include successful objtool ELF open/write cycles, ORC section creation, KLP object generation, and absence of libelf errors from `ERROR_ELF()`. Cross-endian and 32-bit ELF handling depend on the inline accessors here.
