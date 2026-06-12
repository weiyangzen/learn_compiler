# Research: sources/linux/scripts/mod/modpost.c

## Purpose
`modpost.c` is the main host tool for post-processing kernel modules and vmlinux export metadata. It validates symbols, section references, namespaces, version CRCs, device aliases, and emits generated `.mod.c`, `.vmlinux.export.c`, namespace dependency, and `Module.symvers`-style output.

## Important APIs/Data Structures
Core structures include global `modules`, `struct module`, `struct elf_info`, exported/unresolved `struct symbol` lists, and a symbol hashtable. Important functions include `parse_elf()`, `read_symbols()`, `check_sec_ref()`, `check_exports()`, `write_mod_c_file()`, `read_dump()`, and `write_dump()`. CLI flags control external-module mode, input dumps, modversions, module support, warn/error policy, namespace handling, trimming, and files read from a list.

## Control Flow
`main()` parses options, checks host/target endian, loads dump files, reads object files directly or from `-T`, computes no-trim symbols, validates modules, optionally handles unused export whitelists, writes per-module generated C files, writes missing namespace dependencies, writes a dump, and exits nonzero if accumulated errors remain.

## Dependencies
It depends on generated `elfconfig.h`, `modpost.h`, `file2alias.c`, `sumversion.c`, `symsearch.c`, ELF headers, mmap file IO, list/hashtable helpers, and kernel metadata sections.

## Integration Points
It is invoked by Kbuild after compiling objects. It consumes `Module.symvers`, module `.mod` lists, ELF symbol/relocation sections, `MODULE_INFO`, `EXPORT_SYMBOL` sections, and device tables; it produces generated sources later compiled and linked into modules.

## Risks
ELF parsing is sensitive to target class, endian, section indexes, relocation semantics, and architecture-specific addend handling. Warning policy is configurable, so CI must choose strict flags for namespace and section mismatch enforcement.

## Test/Build Signals
Signals include generated `.mod.c` files, `.vmlinux.export.c`, `Module.symvers`, namespace dependency files, and diagnostics for unresolved symbols, GPL-only export misuse, section mismatches, or malformed module names.
