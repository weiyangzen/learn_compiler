# Research: sources/linux/tools/objtool/elf.c

## Purpose

`elf.c` is objtool's ELF access and mutation layer. It reads sections, symbols, relocations, and group metadata; provides fast lookup helpers; creates new symbols, sections, data, and relocations; writes patched instructions; and commits changed ELF data back to disk.

## Important APIs and Data Structures

- Lookup APIs include `find_section_by_name()`, `find_symbol_by_offset()`, `find_func_by_offset()`, `find_symbol_containing()`, `find_func_containing()`, `find_symbol_by_name()`, `find_global_symbol_by_name()`, `iterate_global_symbol_by_demangled_name()`, `find_reloc_by_dest_range()`, and `find_reloc_by_dest()`.
- File lifecycle APIs include `elf_open_read()`, `elf_create_file()`, `elf_write()`, and `elf_close()`.
- Mutation APIs include `elf_create_symbol()`, `elf_create_section_symbol()`, `elf_add_string()`, `elf_add_data()`, `elf_create_section()`, `elf_create_rela_section()`, `elf_create_reloc()`, `elf_create_section_pair()`, `elf_init_reloc_text_sym()`, `elf_init_reloc_data_sym()`, and `elf_write_insn()`.
- Internal structures are indexed through hash tables, section symbol lists, relocation hashes, and interval trees for symbol containment.

## Control Flow

`elf_open_read()` initializes libelf, opens the object, reads the ELF header, then calls section, symbol, group-symbol, and relocation readers. Section reading loads non-DWARF section data and indexes sections by number and name. Symbol reading builds symbol objects, demangles compiler suffixes, links symbols to sections, handles local file ownership, and connects cold subfunctions to parent functions. Relocation reading connects relocation sections to base sections, resolves symbols, and hashes by destination.

Mutation helpers add strings/data, create sections and relocation sections, create or move symbols while preserving local/global ordering, initialize relocations, and mark affected sections changed. `elf_write()` updates changed section headers, truncates over-allocated data when needed, flags the ELF dirty, and calls `elf_update()`.

## Dependencies

The file depends on libelf/GELF, POSIX file APIs, Linux alignment/hash/interval-tree helpers, objtool ELF type definitions, relocation type helpers, global `opts`, and warning/error reporting.

## Integration Points

All objtool analysis and metadata generation depends on this file for symbol, section, and relocation lookup. `check.c` creates generated sections and relocations through it. Architecture ORC writers call `elf_init_reloc_text_sym()`. Patch paths call `elf_write_insn()`. `builtin-check.c` calls open/write/close lifecycle APIs.

## Risks

Symbol insertion must preserve `.symtab` local/global ordering and update existing relocations when indexes move. Relocation allocation must update symbol back-pointers and relocation hashes after reallocating arrays. Section data ownership differs between libelf-owned buffers and objtool-allocated buffers, which is why relocation growth copies original buffers carefully. Demangling and cold-function parent detection are heuristic and compiler-output dependent.

## Test and Build Signals

Signals include successful reading of normal and empty object files, correct lookup of symbols and relocations, valid generated `.rela.*` sections, no duplicate relocation errors, successful write-back after metadata creation or instruction patching, and linker acceptance of objtool-modified objects.
