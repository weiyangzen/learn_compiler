# Research: sources/linux/tools/lib/bpf/elf.c

## Purpose

`elf.c` provides libbpf ELF symbol-resolution helpers used to convert symbol names or glob patterns into file offsets. These offsets are needed for uprobe-style attachments and batch symbol resolution against binaries and shared libraries.

## Important APIs/Data Structures

- `elf_open()` and `elf_close()` manage a `struct elf_fd` containing a file descriptor and `Elf *`.
- `elf_find_func_offset()` resolves one function symbol in an already-open ELF object.
- `elf_find_func_offset_from_file()` wraps open, resolve, and close for one symbol.
- `elf_resolve_syms_offsets()` resolves a list of exact symbol names and returns an allocated offset array.
- `elf_resolve_pattern_offsets()` resolves all function symbols matching a glob pattern and returns an allocated offset array and count.
- `struct elf_sym_iter` abstracts iteration over a symbol table and optional GNU version sections.
- `struct elf_sym` stores a symbol name, `GElf_Sym`, containing-section header, version index, and hidden flag.

## Control Flow

`elf_open()` initializes libelf, opens the binary read-only with close-on-exec, and starts an mmap-backed ELF session. `elf_sym_iter_new()` locates a symbol section of a requested type, reads its linked string table, and, for dynamic symbols, optionally finds GNU version and version-definition sections.

`elf_sym_iter_next()` walks symbol entries, filters by symbol type, resolves the name, finds the containing section, records section metadata, and records version information when present. `symbol_match()` compares an input name against unversioned or versioned symbol forms, including dynamic-symbol version lookup through `elf_get_vername()`.

`elf_find_func_offset()` searches dynamic symbols first and then normal symbols. It handles names with optional `@` or `@@` versions, converts virtual symbol addresses into file offsets with `elf_sym_offset()`, tolerates duplicate symbols at the same offset, prefers non-weak bindings, and reports ambiguity for multiple non-weak offsets.

Batch exact resolution sorts requested names and uses `bsearch()` while iterating symbol tables. Pattern resolution scans function symbols and appends offsets for names matching `glob_match()`, stopping after the first symbol section with matches to avoid duplicates.

## Dependencies

This file depends on libelf/GELF, POSIX file operations, GNU version-section definitions, Linux kernel utility macros, and libbpf internals for logging, errors, memory growth, and `glob_match()`. It uses `calloc`, `qsort`, `bsearch`, and libelf APIs such as `elf_begin()`, `elf_nextscn()`, `gelf_getsym()`, `elf_strptr()`, and version helpers.

## Integration Points

The resolved file offsets feed libbpf's uprobe and multi-uprobe attach flows. Exact and pattern helpers support APIs that attach by symbol list or wildcard. Version-aware matching lets callers disambiguate shared-library functions, while weak/non-weak handling keeps common ELF duplicate-symbol patterns usable.

## Risks

Address-to-offset conversion depends on correct containing-section metadata; unusual ELF layouts can produce incorrect offsets if section lookup fails or symbols use special section indices. Version handling only uses GNU version-definition data when present. Exact batch resolution uses `bsearch()` on names and may only return one duplicate request entry for repeated identical input names. Ambiguous strong matches are treated as format/search errors to avoid attaching to an arbitrary address.

## Test/Build Signals

Build signals include successful linking against libelf. Runtime signals include resolving symbols from stripped binaries, fully static binaries, shared libraries, versioned symbols, weak/strong duplicates, pattern matches, no-match errors, invalid ELF files, and uprobe attachment tests that confirm the returned offsets point to the intended functions.
